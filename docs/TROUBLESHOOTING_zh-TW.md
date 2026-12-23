# 疑難排解指南 - NetApp ONTAP 儲存外掛

## 快速診斷指令

```bash
# 檢查儲存狀態
pvesm status

# 檢查 PVE daemon 日誌
journalctl -xeu pvedaemon --since "10 minutes ago"

# 檢查 iSCSI session
iscsiadm -m session

# 檢查多重路徑裝置
multipathd show maps

# 檢查 ONTAP API 連線
curl -k -u username:password https://ONTAP_IP/api/cluster
```

---

## 安裝問題

### 外掛未載入

**症狀**：
- `pvesm add --help` 未顯示 `netappontap`
- 錯誤：`unknown storage type 'netappontap'`

**診斷**：

```bash
# 確認外掛檔案存在
ls -la /usr/share/perl5/PVE/Storage/Custom/NetAppONTAPPlugin.pm

# 檢查語法錯誤
perl -I /usr/share/perl5 -c /usr/share/perl5/PVE/Storage/Custom/NetAppONTAPPlugin.pm

# 檢查外掛載入日誌
journalctl -xeu pvedaemon | grep -i "netapp\|plugin\|error"
```

**解決方式**：

1. **重新安裝外掛**：
   ```bash
   dpkg -i jt-pve-storage-netapp_*.deb
   systemctl restart pvedaemon pveproxy
   ```

2. **檢查相依套件**：
   ```bash
   apt install -f
   ```

3. **驗證 Perl 模組**：
   ```bash
   perl -MPVE::Storage -e 'print "OK\n"'
   ```

### API 版本警告

**症狀**：
- 警告：`Plugin ... is implementing an older storage API`

**解決方式**：
此為告知性警告，外掛仍可運作。若要消除警告，請升級至最新版外掛。

外掛回報的是它自己和執行中的 Proxmox VE 都支援的最高 storage API 版本，所以只有 Proxmox VE 比外掛新的時候才會出現這個警告。0.2.33 支援到 APIVER 17（Proxmox VE 9.3，libpve-storage-perl 9.1.18 以上）。Proxmox VE 9.2 的節點如果已更新到 libpve-storage-perl 9.1.12 至 9.1.16（APIVER 16），搭配 0.2.32 以前的版本也會看到這個警告。

升級外掛後，請在每個節點執行 `systemctl restart pvedaemon pvestatd pveproxy`。`reload` 不會載入新的程式碼。

---

## 儲存設定問題

### 儲存未啟用

**症狀**：
- `pvesm status` 顯示儲存為 inactive
- 無法在儲存上建立 VM

**診斷**：

```bash
# 檢查儲存設定
pvesm config <storage-id>

# 測試 ONTAP API
curl -k -u <username>:<password> https://<portal>/api/cluster

# 檢查詳細錯誤
journalctl -xeu pvedaemon | grep -i "netapp\|ontap" | tail -20
```

**常見原因與解決方式**：

1. **認證錯誤**：
   ```bash
   # 測試認證
   curl -k -u pveadmin:password https://192.168.1.100/api/cluster

   # 更新密碼
   pvesm set <storage-id> --ontap-password 'NewPassword'
   ```

2. **網路連線問題**：
   ```bash
   # 測試連線
   ping <ontap-portal>
   nc -zv <ontap-portal> 443

   # 檢查防火牆
   iptables -L -n | grep 443
   ```

3. **SSL 憑證問題**：
   ```bash
   # 暫時關閉 SSL 驗證
   pvesm set <storage-id> --ontap-ssl-verify 0
   ```

4. **SVM 無法存取**：
   ```bash
   # 於 ONTAP 檢查 SVM 狀態
   vserver show -vserver <svm-name>

   # 檢查 iSCSI 服務
   vserver iscsi show -vserver <svm-name>
   ```

### ONTAP 升級或重載時，儲存短暫顯示「inactive」

**症狀**：
- 某 netappontap 儲存在 Web UI 短暫變成 `inactive`、幾秒後又恢復，尤其在 ONTAP／韌體升級(控制器 takeover/giveback)期間，或 ONTAP 重載時。
- `journalctl -u pvestatd` 出現短暫的 `unreachable ... Reason: ... read timeout`，會自己消失。

**這是 v0.2.19+ 的預期設計行為，而且不影響執行中的 VM**。

- pvestatd 健康路徑(`activate_storage`／`status`)採用短逾時且不重試(`ontap-status-timeout`，預設 5s)。ONTAP 一時變慢時，外掛快速失敗、下一輪約 10s 的輪詢就恢復，而不會拖住 pvestatd、也不會把同節點**其他**儲存一起拖成 `inactive`。
- 全程**執行中的 VM I/O 不中斷**——`inactive` 只影響狀態顯示與新操作，不影響已啟用的裝置。可用 `multipath -ll` 確認(該 LUN 的路徑維持 `active ready running`)。

**該怎麼做**：
- 若一兩輪內就恢復，不必處理——這就是預期的 fast-fail 行為。
- 若是**重載但健康**的 ONTAP 經常閃爍，把健康路徑逾時調大：
  ```bash
  pvesm set <storeid> --ontap-status-timeout 10   # 預設 5,範圍 1-30
  ```
- 閃爍期間**不要**手動 `multipath -f` 或移除裝置——讓它自己恢復。

**若一直沒有恢復**——整段 takeover 期間都維持 `inactive`——**請先檢查
`ontap-portal`**。

takeover 造成的 API 中斷應該是數秒，而不是數分鐘。若執行中的 VM 一切正常，該儲存
卻一直 `inactive` 到 giveback 為止，最常見的原因是 `ontap-portal` 指向了故障那台
控制器的**節點**管理 LIF。節點管理 LIF 不會遷移，叢集管理 LIF 與 SVM 管理 LIF 才會。

```bash
# 該儲存實際指向哪個位址？
pvesm status --storage <storeid>
grep -A5 "^netappontap: <storeid>" /etc/pve/storage.cfg

# 在 ONTAP 上——那個位址是叢集管理 LIF 嗎？
network interface show -role cluster-mgmt
```

**如何改指向**：`ontap-portal` 是 *fixed* 屬性，無法用 `pvesm set` 變更(PVE 會把
fixed 屬性完全排除在更新 API 之外)。請改為直接編輯 `/etc/pve/storage.cfg`——它位於
叢集檔案系統上，在任一節點編輯一次即全叢集生效，PVE 下次讀取時就會採用，不需重啟服務。

```
netappontap: <storeid>
        ontap-portal <cluster-mgmt-ip>      # <-- 改這一行
        ...
```

這個設定與資料路徑無關——iSCSI／FC LIF 是另外向 ONTAP 查詢取得的，因此變更
`ontap-portal` 不會影響 multipath 或執行中的 I/O。

### 重新啟用「在 ONTAP 故障期間被停用」的儲存

若你曾用 `pvesm set <storeid> --disable 1` 停用儲存以度過 ONTAP 故障，**重新啟用前，請先把所有叢集節點的外掛升級到最新版**，再啟用。若在某些節點還跑舊版外掛時就先啟用，可能會再次觸發原本的問題(請求風暴打爆 ONTAP 管理閘道)。

```bash
# 在每個有掛這個儲存的節點上:
dpkg -i jt-pve-storage-netapp_<latest>-1_all.deb
systemctl restart pvestatd pvedaemon pveproxy   # 確保新 code 已載入

# 等所有節點都升級完、且確認 ONTAP 回應正常後,才:
pvesm set <storeid> --disable 0
journalctl -u pvestatd -f                        # 觀察 status update time 維持低值
```

### 遷移密碼之後認證失敗（0.2.28 以上）

**症狀**：
- 儲存原本正常，執行 `pvesm set <storeid> --ontap-password ...` 之後就無法認證。
- 有些節點失敗、有些節點正常。

**原因**：自 0.2.28 起密碼改存於 `/etc/pve/priv/storage/<storeid>.pw`，不再放 `/etc/pve/storage.cfg`，而遷移動作會把明文從 `storage.cfg` 移除。這兩個檔案都是叢集共用，移除會同時對所有節點生效 —— 但還在跑 0.2.28 以前版本的節點只讀內嵌值，現在等於完全沒有密碼。

**修正方式**：把其餘節點升級。

```bash
# 哪些節點的外掛還是舊版？
for n in $(pvecm nodes | awk 'NR>3 {print $3}' | tr -d '()'); do
    echo -n "$n: "; ssh "$n" "dpkg-query -W -f='\${Version}' jt-pve-storage-netapp"; echo
done

# 在每個版本落後的節點上：
dpkg -i jt-pve-storage-netapp_<version>-1_all.deb
systemctl restart pvestatd pvedaemon pveproxy
```

**請務必在叢集中每個節點都是 0.2.28 或更新版本之後才執行遷移**。這也是外掛刻意不做自動遷移的原因。

**若需要降版到 0.2.28 以前**，請手動把密碼加回 `/etc/pve/storage.cfg` —— 舊版程式並不認得 priv 檔：

```bash
cat /etc/pve/priv/storage/<storeid>.pw     # 要還原的值
# 然後在該儲存的區段中加入一行：
#         ontap-password <值>
```

### 設定錯誤

**症狀**：
- 出現缺少或無效選項的錯誤訊息

**解決方式**：

確認所有必要選項皆已設定：
```bash
pvesm config <storage-id>

# 必要選項：
# - ontap-portal
# - ontap-svm
# - ontap-aggregate
# - ontap-username
# - ontap-password
```

---

## iSCSI 問題

### 沒有 iSCSI Session

**症狀**：
- `iscsiadm -m session` 未顯示任何 session
- 無法存取 LUN

**診斷**：

```bash
# 檢查 iSCSI daemon
systemctl status iscsid

# 檢查 target
iscsiadm -m discovery -t sendtargets -p <ontap-ip>

# 檢查 initiator 名稱
cat /etc/iscsi/initiatorname.iscsi
```

**解決方式**：

1. **啟動 iSCSI daemon**：
   ```bash
   systemctl enable --now iscsid
   ```

2. **探索並登入**：
   ```bash
   # 探索 target
   iscsiadm -m discovery -t sendtargets -p <ontap-data-ip>

   # 登入所有已探索的 target
   iscsiadm -m node --login
   ```

3. **檢查 ONTAP 上的 igroup**：
   ```bash
   # 於 ONTAP CLI
   igroup show -vserver <svm>

   # 驗證 initiator 已加入
   igroup show -vserver <svm> -igroup pve_*
   ```

### 建立後找不到 LUN

**症狀**：
- 磁碟建立成功
- `/dev/` 下未出現對應裝置

**診斷**：

```bash
# 檢查新裝置
lsscsi

# 檢查多重路徑
multipath -ll

# 於 ONTAP 檢查 LUN 映射
# lun show -vserver <svm> -mapped
```

**解決方式**：

1. **重新掃描 iSCSI session**：
   ```bash
   iscsiadm -m session --rescan
   ```

2. **重新掃描 SCSI hosts**：
   ```bash
   for host in /sys/class/scsi_host/host*/scan; do
       echo "- - -" > $host
   done
   ```

3. **重載多重路徑**：
   ```bash
   multipathd reconfigure
   multipath -v2
   ```

4. **完整重新掃描程序**：
   ```bash
   iscsiadm -m session --rescan
   sleep 2
   for host in /sys/class/scsi_host/host*/scan; do echo "- - -" > $host; done
   sleep 2
   multipathd reconfigure
   ```

### Session 逾時

**症狀**：
- iSCSI session 斷線
- 操作過程出現 I/O 錯誤

**解決方式**：

1. **調整 `/etc/iscsi/iscsid.conf` 中的逾時值**：
   ```ini
   node.session.timeo.replacement_timeout = 120
   node.conn[0].timeo.noop_out_interval = 5
   node.conn[0].timeo.noop_out_timeout = 5
   ```

2. **重啟 iSCSI**：
   ```bash
   systemctl restart iscsid
   iscsiadm -m node --logout
   iscsiadm -m node --login
   ```

---

## 多重路徑問題

### 多重路徑裝置未建立

**症狀**：
- `lsscsi` 可見多條路徑
- 沒有 `/dev/mapper/` 裝置

**診斷**：

```bash
# 檢查 multipathd 狀態
systemctl status multipathd

# 檢查設定
cat /etc/multipath.conf

# 顯示路徑
multipathd show paths

# 顯示 map
multipathd show maps
```

**解決方式**：

1. **啟動 multipathd**：
   ```bash
   systemctl enable --now multipathd
   ```

2. **加入 NetApp 設定 (安全設定)**：
   ```bash
   cat >> /etc/multipath.conf << 'EOF'
   devices {
       device {
           vendor "NETAPP"
           product "LUN C-Mode"
           path_grouping_policy group_by_prio
           path_selector "queue-length 0"
           path_checker tur
           features "2 pg_init_retries 50"
           no_path_retry 30
           hardware_handler "1 alua"
           prio alua
           failback immediate
           rr_weight uniform
           rr_min_io_rq 1
           fast_io_fail_tmo 5
           dev_loss_tmo 60
       }
   }
   EOF

   systemctl restart multipathd
   ```

   > **警告**：請勿使用 `features "3 queue_if_no_path pg_init_retries 50"` 或 `dev_loss_tmo infinity`。這些設定會導致當 LUN 無法使用時，整個 PVE 節點卡住。詳情請參閱 [CONFIGURATION_zh-TW.md](CONFIGURATION_zh-TW.md#多重路徑-multipath-設定)。

3. **重新設定多重路徑**：
   ```bash
   multipathd reconfigure
   multipath -v2
   ```

### 殘留的多重路徑裝置

**症狀**：
- LUN 刪除或 VM 移除後，舊的多重路徑裝置仍然存在
- 裝置顯示所有路徑為 `failed faulty running`
- 可能出現在未執行刪除操作的叢集節點上
- `lsblk` 與 `multipath -ll` 仍顯示已刪除的 LUN

**根本原因**：
- 在某節點刪除 LUN 時，**其他**節點仍保留本地 SCSI 裝置
- 核心不會自動移除已解除映射 LUN 的 SCSI 裝置
- 多重路徑 map 會持續存在直到明確清除

**v0.2.2+ 自動解法**：

此問題現已自動處理。外掛會追蹤曾出現過的 WWID，並於每次 `status()` 輪詢時執行 orphan 清除 (背景 fork、非阻塞)。若從舊版升級，只要等待下一次 status 輪詢，殘留裝置就會被清除。

```bash
# 驗證 orphan 清除是否正常運作
journalctl -u pvedaemon --since "5 minutes ago" | grep "Orphan cleanup"
# 預期：「Orphan cleanup: processed N stale WWID(s)」
```

**手動清除 (僅在 v0.2.2 前遺留情況下需要)**：

```bash
# 1. 識別殘留 WWID - 找出所有路徑顯示為 "failed faulty running" 的項目
multipath -ll

# 2. 僅清除特定殘留 WWID (小寫 -f)
multipath -f 3600a09807770457a795d5a7653705853

# 3. 移除該 WWID 殘留的 SCSI 裝置
for sd in $(lsscsi | grep NETAPP | awk '{print $NF}'); do
    devname=$(basename $sd)
    wwid=$(cat /sys/block/$devname/device/wwid 2>/dev/null)
    if [[ "$wwid" == *"3600a09807770457a795d5a7653705853"* ]]; then
        echo 1 > /sys/block/$devname/device/delete
    fi
done
```

**警告 - 不要使用 `multipath -F`**：

> `multipath -F` (大寫 F) 會清除系統上所有未使用的多重路徑 map。在混合環境中 (例如本外掛加上手動設定的 iSCSI LVM)，會中斷當下沒有 I/O 的任何儲存，包括：
> - 當下沒有執行 VM 的節點上手動設定的 iSCSI/FC LVM 儲存
> - 其他處於閒置狀態的儲存外掛裝置
>
> 恢復時需在各受影響節點執行 `systemctl reload multipathd` 或 `iscsiadm -m session --rescan`，必要時還需重新掃描 LVM。
>
> **請一律使用 `multipath -f <wwid>` (小寫) 以清除特定裝置**。

**混合環境情境 (手動 iSCSI LVM 與本外掛並存)**：

| 症狀 | 原因 | 解法 |
|------|------|------|
| 執行 `multipath -F` 後手動 LVM 消失 | `-F` 清除了閒置節點上未使用的 map | `systemctl reload multipathd` |
| 遷移 VM 至「故障」節點仍顯示儲存離線 | LVM 外掛不會自動重新掃描 multipath | 同上 + `pvesm set <id> --disable 0` 重新啟用 |
| 遠端節點刪除後本外掛出現殘留 | 其他節點不知道 LUN 已消失 | v0.2.2 自動處理；舊版需手動清除 |

---

## Proxmox VE 9.3：SAN 檢視與叢集 multipath

### SAN 檢視讓本外掛的 LUN 可以被抹除

**症狀**：在**節點 > SAN** 中，屬於本儲存的 NETAPP LUN 顯示 `usage: unused`、沒有 `used-by-storage`、`multipath: unmanaged`，而且可以執行**抹除**和**建立 volume group**。

**原因**：SAN 檢視是 Proxmox VE 9.3 新增的功能。它認定 LUN 使用中的情況有：上面有 LVM volume group、經由某個儲存 `target` 所指定的 iSCSI target 存取、屬於 NVMe-oF 儲存、是 LVM base volume，或者**目前檢視的這個節點**上有程序以寫入模式開著它。Proxmox VE 沒有提供任何方式讓第三方外掛宣告自己的 LUN。在 `per-node` igroup 模式下，每顆 LUN 都映射到所有節點，所以在 guest 沒有執行的其他節點上，它的磁碟看起來都是未使用。**抹除它就等於毀掉這個 guest 的磁碟。**

**解決方式（iSCSI）**：把 `target` 設為 SVM 的 iSCSI target IQN（請參考設定參考中的 `target` 選項）：

```bash
pvesm set <storeid> --target <SVM 的 target IQN>
```

設定後，SAN 檢視會拒絕抹除這些 LUN、拒絕在上面建立 volume group，並顯示這個儲存是它們的擁有者。0.2.33 起，沒有設定 `target` 的節點每天會在日誌裡記錄一次完整指令。

請先把**每個**節點的外掛升到 0.2.33。跑舊版外掛的節點每次讀取設定都會印出 `unexpected property 'target'`，而且只要它寫入 `storage.cfg`，就會把 `target` 拿掉。

**FC**：沒有對應的做法。FC LUN 沒有 target IQN，SAN 檢視無法得知哪些 FC LUN 屬於本外掛。FC 儲存絕對不要從 SAN 檢視抹除或重新利用 NETAPP LUN。請先在 ONTAP 上確認這顆 LUN（`lun show -serial <serial>`，serial 是 WWID 的一部分）。

### Proxmox VE 寫入的 multipath drop-in

Proxmox VE 9.3 可以在叢集層級管理 multipath。管理員使用這個功能時，它會寫入 `/etc/multipath/conf.d/pve-defaults.conf`（`auto_resize grow_only`）、`pve-overrides.conf` 和 `pve-aliases.conf`；這些檔案有變動時，`pvestatd` 會執行 `multipathd reconfigure`。本外掛的 postinst 只寫 `/etc/multipath.conf`，從不寫 `pve-*.conf`，兩者不會衝突。不過其中兩項設定會影響本外掛的裝置：

- **不要把本外掛的 LUN 加進 Proxmox VE 的 multipath 清單並設定 `alias`。** 外掛一律用 `/dev/mapper/<wwid>` 找裝置。設了 alias，map 就會改名，外掛就找不到執行中 guest 的磁碟。只加入、不設 alias 不會影響外掛，但也不能防止 LUN 被抹除（只有 `target` 能）。
- **叢集層級的 overrides 也會套用到 NETAPP 裝置。** multipath 的 `overrides` 區段優先於 NETAPP 的 `device` 區段。請讓其中的 `no_path_retry` 保持有限值，不要設成 `queue`（原因見上方「殘留的多重路徑裝置」）。

`auto_resize grow_only` 與本外掛相容。調整大小之後，外掛仍會自己執行 `multipathd resize map`。

---

## 快照問題

### 快照建立失敗

**症狀**：
- 建立 VM 快照時出錯
- ONTAP 上未出現快照

**診斷**：

```bash
# 檢查 ONTAP 快照
# 於 ONTAP：snapshot show -vserver <svm> -volume pve_*

# 檢查 PVE 日誌
journalctl -xeu pvedaemon | grep -i snapshot
```

**解決方式**：

1. **確認 volume 存在**：
   ```bash
   # 於 ONTAP
   vol show -vserver <svm> -volume pve_<storage>_<vmid>_*
   ```

2. **檢查快照空間**：
   ```bash
   # 於 ONTAP
   vol show -vserver <svm> -fields percent-snapshot-space
   ```

3. **驗證 API 權限**：
   ```bash
   # 於 ONTAP
   security login role show -vserver <svm> -role <role> -cmddirname snapshot
   ```

### 快照還原失敗

**症狀**：
- 還原操作失敗
- 錯誤：`volume is busy`

**解決方式**：

1. **確認 VM 已停機**：
   ```bash
   qm stop <vmid>
   ```

2. **檢查是否有活動中的 session**：
   ```bash
   iscsiadm -m session | grep <volume-name>
   ```

3. **中斷 volume 連線**：
   ```bash
   # 可能需要手動中斷連線
   iscsiadm -m node -T <target> -p <portal> --logout
   ```

---

## 權限問題

### ONTAP API 權限遭拒

**症狀**：
- HTTP 403 錯誤
- 日誌出現 `access denied`

**診斷**：

```bash
# 測試 API 存取
curl -k -u <user>:<pass> https://<portal>/api/storage/volumes

# 檢查 ONTAP 上的權限
security login role show -vserver <svm> -role <role>
```

**解決方式**：

加入缺少的權限：
```bash
# 於 ONTAP CLI
security login role create -vserver <svm> -role <role> -cmddirname "volume" -access all
security login role create -vserver <svm> -role <role> -cmddirname "lun" -access all
security login role create -vserver <svm> -role <role> -cmddirname "igroup" -access all
security login role create -vserver <svm> -role <role> -cmddirname "snapshot" -access all
```

---

## 效能問題

### I/O 效能緩慢

**診斷**：

```bash
# 檢查多重路徑狀態
multipathd show maps format "%n %S %P"

# 檢查路徑健康
multipathd show paths format "%d %T %t %s"

# 檢查 iSCSI 統計
iscsiadm -m session -P 3
```

**解決方式**：

1. **啟用 queue_if_no_path**：
   ```bash
   # 於 /etc/multipath.conf
   defaults {
       features "3 queue_if_no_path pg_init_retries 50"
   }
   ```

2. **使用多路徑**：
   - 設定多個 iSCSI 資料 LIF
   - 確認多重路徑設定正確

3. **檢查網路**：
   ```bash
   # 測試吞吐量
   iperf3 -c <ontap-ip>
   ```

---

## 復原程序

### 節點故障後復原

1. **在新節點 / 已復原的節點上**：
   ```bash
   # 確認服務啟動
   systemctl start iscsid multipathd

   # 探索 target
   iscsiadm -m discovery -t sendtargets -p <ontap-ip>

   # 登入
   iscsiadm -m node --login

   # 重新設定多重路徑
   multipathd reconfigure
   ```

2. **重啟 PVE 服務**：
   ```bash
   systemctl restart pvedaemon pveproxy
   ```

### 清除孤立資源

在 ONTAP 上識別並清除孤立 volume：

```bash
# 列出所有由外掛管理的 volume
vol show -vserver <svm> -volume pve_*

# 檢查 volume 是否已映射
lun show -vserver <svm> -path /vol/pve_*/* -mapped

# 若 volume 已孤立 (無對應 VM)：
vol offline -vserver <svm> -volume <vol-name>
vol delete -vserver <svm> -volume <vol-name>
```

---

## 日誌位置

| 元件 | 日誌指令 |
|------|---------|
| PVE Daemon | `journalctl -xeu pvedaemon` |
| iSCSI | `journalctl -u iscsid` |
| Multipath | `journalctl -u multipathd` |
| 系統 | `dmesg \| grep -i scsi` |

---

## 無法刪除 Volume：Plugin 管理的 LUN 上有 LVM

**症狀**：
```
Cannot delete volume 'vm-XXXXX-disk-0': device /dev/mapper/3600a... is still in use.
[HOLDERS] Device has N holder(s):
    /dev/dm-XX (3600a...-part3)
      sub-holder: /dev/dm-XX (pbs-data)
  Detected LVM VG(s): pbs
```

**原因**：有人直接在 plugin 管理的 multipath LUN（或其 partition）上，於 PVE 主機層級建立了 LVM volume group。常見情境：
- 在 plugin LUN 的 partition 上建立 PBS（Proxmox Backup Server）儲存
- 在 plugin LUN 上手動建立 LVM VG 作為主機層級儲存
- 主機 LVM 自動啟用了 VM 磁碟內部的 VG（PVE 7->8->9 升級時未設定 lvm.conf global_filter）

Plugin 管理的 LUN 設計上專供 PVE 作為 VM/CT 磁碟使用（整顆 LUN 傳遞給 QEMU）。在上面建立主機層級的 LVM 會與 plugin 的生命週期管理衝突。

**解決方式**：

1. 確認 LVM VG 資料已不再需要（或已遷移至其他位置）。

2. 停用 VG：
   ```bash
   vgchange -an <vg_name>
   ```

3. 如果 VG 名稱重複（兩個 VG 同名）：
   ```bash
   # 找到正確的 UUID
   vgs -o vg_name,vg_uuid,pv_name
   # 透過 UUID 停用
   vgchange -an --select 'vg_uuid=<UUID>'
   ```

4. 重新執行刪除：
   ```bash
   pvesm free <storage>:<volname>
   ```

**預防措施**：
- 不要在 plugin 管理的 LUN 上建立 LVM、PBS 儲存或任何主機層級儲存
- 主機層級 LVM 需求請使用客戶自行管理的儲存（例如手動 iSCSI LVM）
- 在 `/etc/lvm/lvm.conf` 中加入 `global_filter` 以防止自動啟用：
  ```
  global_filter = [ "r|/dev/mapper/360.*|", "r|/dev/dm-|", "a|.*|" ]
  ```

## 無法刪除 Volume：Bare Partition Holders (v0.2.7 已修復)

**症狀（v0.2.6 及更早版本）**：
```
Cannot delete volume: device is still in use (mounted, has holders, or open by process)
```
所有磁碟刪除都失敗，即使磁碟上沒有 LVM 或掛載。

**原因**：當 kernel 偵測到 VM 磁碟內有 partition table 時，會自動在 multipath LUN 上建立 partition dm 裝置。在 v0.2.7 之前，`is_device_in_use()` 將所有 holder 都視為「使用中」，包括這些無害的 partition 殘留。

**解決方式**：升級至 v0.2.7 或更新版本。Plugin 現在能正確忽略 bare kpartx partition holder（上面沒有 LVM/掛載/swap），同時在 partition 有真正的 sub-holder 時仍會阻擋刪除。

---

## 儲存斷線後的恢復程序

當 ONTAP 系統長時間無法連線（網路中斷、ONTAP 重啟、controller failover 超過 multipath `no_path_retry` 時間），請依以下程序確認與恢復。

### 步驟 1：確認儲存可連線

```bash
# API 連線
curl -sk -u <user>:<password> https://<ontap-ip>/api/cluster/nodes \
    | grep -q '"name"' && echo "API OK" || echo "API 仍失敗"

# iSCSI session
iscsiadm -m session
# 預期：所有設定的 portal 都顯示 active session

# Multipath 路徑
multipath -ll | grep -A4 NETAPP
# 預期：所有路徑為「active ready running」
```

### 步驟 2：檢查掛起的程序

```bash
# 找出 D-state 程序（不可中斷的睡眠狀態）
ps -eo pid,stat,comm | awk '$2 ~ /D/'
# 預期：空（沒有 D-state 程序）

# 若出現 D-state 程序：絕對不要 kill -9。等它自己結束（kernel 內部
# 操作會逾時），或重新開機節點。
```

### 步驟 3：確認 VM I/O 已恢復

對每台使用 NetApp 儲存的執行中 VM：

```bash
# 在 VM 內檢查檔案系統狀態
dmesg | tail -50 | grep -iE 'I/O error|read-only|remount'

# 若中斷期間檔案系統變成唯讀：
mount -o remount,rw <掛載點>
# 或重啟 VM 以恢復完整檔案系統狀態
```

### 步驟 4：檢查 plugin 追蹤狀態

```bash
# WWID 追蹤檔應反映當前 ONTAP 上的 LUN
cat /var/lib/pve-storage-netapp/<storeid>-wwids.json | python3 -m json.tool

# 強制觸發 status() poll 進行自動匯入
pvesm status | grep <storeid>
# 預期：active，容量為非零值
```

### 步驟 5：檢查殘留裝置

若中斷期間其他節點刪除了 LUN：

```bash
# 找尋過期的 multipath 裝置
multipath -ll | grep -B1 NETAPP | grep "failed faulty"

# 若有：plugin 的 status() 背景清理會在 1-2 次 poll 內自動移除。
# 必要時手動觸發：
pvesm status > /dev/null
sleep 30
pvesm status > /dev/null

# 驗證清理完成
multipath -ll | grep -B1 NETAPP | grep "failed faulty"
# 預期：空
```

### 步驟 6：確認警示已清除

若有監控系統收 syslog/journal，確認儲存恢復訊息已出現：

```bash
journalctl -t pve-storage-netapp --since "1 hour ago"
# 預期：「Storage 'X' reachable again after N consecutive failures」
```

---

## Proxmox VE 節點突然斷電後的恢復

當 Proxmox VE 節點未正常關機就斷電。

### 會發生什麼

- VM 的記憶體狀態會遺失。ONTAP LUN 上的資料是 crash-consistent（寫入要嘛完整、要嘛缺失，不會有部分損毀）。
- iSCSI session 會突然中斷。ONTAP 會保留 LUN reservation 直到逾時。
- Plugin 追蹤檔（`/var/lib/pve-storage-netapp/`）保留於本機磁碟，重開機後仍存在。
- Plugin lock 檔（`/var/run/pve-storage-netapp/`）會被清除（tmpfs，重開機後消失）。

### 恢復程序

```bash
# 1. 節點開機後確認服務
systemctl is-active iscsid multipathd pvedaemon pvestatd pveproxy
# 預期：全部 active

# 2. 確認 iSCSI session 已重新連線
iscsiadm -m session
# 預期：所有設定的 ONTAP LIF 都有 session

# 3. 確認 multipath
multipath -ll | head -20
# 預期：NETAPP 裝置可見，所有路徑為 active

# 4. 確認 plugin 儲存
pvesm status | grep netapp
# 預期：active

# 5. 若 VM 在 HA 群組中，檢查是否已遷移到其他節點
pvecm status
ha-manager status
```

### LUN reservation timeout

ONTAP 的 LUN reservation 預設逾時為 30-60 秒。若在逾時前嘗試在此節點啟動 VM，會看到 SCSI reservation conflict 錯誤。等待 60 秒後再試。

縮短逾時（建議用於 HA 場景）：

```
# 在 ONTAP CLI
vserver iscsi reservation modify -vserver <svm> -timeout 30
```

建議值：
- **30 秒**（推薦，平衡）
- 60s = ONTAP 預設值，保守
- < 20s 不建議（暫時性網路抖動可能誤觸 cleanup）

---

## 更新 ONTAP 密碼

ONTAP API 使用者密碼變更時，每個 Proxmox VE 節點都必須更新。叢集檔案系統會自動同步 `/etc/pve/storage.cfg`，但 pvedaemon/pvestatd 中快取的 API client 物件必須清除。

### 程序

```bash
# 1. 先在 ONTAP 端改密碼
ssh <ontap-cluster> "security login password -username pveadmin"
# 或透過 OnCommand System Manager UI

# 2. 更新 PVE 儲存設定（在任一節點執行；
#    /etc/pve/storage.cfg 會自動複製到所有節點）
pvesm set <storage-id> --ontap-password '<新密碼>'

# 3. 確認設定已更新
grep ontap-password /etc/pve/storage.cfg

# 4. 在每個 PVE 節點 reload 服務以清除快取的 API client
for node in $(pvecm nodes 2>/dev/null | awk 'NR>3 {print $3}'); do
    ssh root@$node "systemctl reload pvedaemon pvestatd pveproxy"
done

# 5. 確認所有節點儲存可連線
pvesm status | grep <storage-id>
# 預期：active
```

### 跳過步驟 4 會發生什麼

Plugin 在記憶體中快取 `LWP::UserAgent` 物件 5 分鐘。若不 reload 服務：
- pvestatd 會繼續用舊密碼直到快取過期（5 分鐘）。
- 此期間的操作會收到 HTTP 401，plugin 會用重新初始化 retry。
- 症狀：`pvesm status` 顯示 `active`，但 `journalctl -u pvedaemon` 中有錯誤訊息。

### 密碼含特殊字元

若密碼含 shell 特殊字元（`$`、`!`、反引號等），務必用單引號包起來：

```bash
# 安全：單引號保留所有特殊字元
pvesm set <storage-id> --ontap-password '$omeP@ss!w0rd`'

# 危險：雙引號會展開 $ 和反引號
pvesm set <storage-id> --ontap-password "$omeP@ss"  # 錯誤
```

---

## 取得協助

1. **收集診斷資訊**：
   ```bash
   pvesm status
   iscsiadm -m session
   multipathd show maps
   journalctl -xeu pvedaemon --since "1 hour ago" > pvedaemon.log
   ```

2. **查閱文件**：
   - [QUICKSTART_zh-TW.md](QUICKSTART_zh-TW.md)
   - [CONFIGURATION_zh-TW.md](CONFIGURATION_zh-TW.md)
   - [NAMING_CONVENTIONS_zh-TW.md](NAMING_CONVENTIONS_zh-TW.md)

3. **回報問題**：
   - GitHub Issues：https://github.com/jasoncheng7115/jt-pve-storage-netapp/issues
   - 請提供：PVE 版本、ONTAP 版本、錯誤訊息、日誌

---

## 致謝

特別感謝 **NetApp** 慷慨提供開發與測試環境，使本專案得以順利完成。

我們特別感謝 **NetApp 原廠**協助提供開發測試環境，使本專案得以順利完成。
