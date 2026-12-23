# 設定參考文件 - NetApp ONTAP 儲存外掛

## 免責聲明

> **警告：本專案為新開發的外掛，使用風險請自行承擔**。
>
> - **iSCSI 協定已經過測試，但尚未在正式環境中廣泛驗證**
> - **FC (Fibre Channel) 協定尚未完成完整驗證**
> - 部署前請務必在非正式環境中充分測試
> - 完整免責聲明與已知限制請參閱 README_zh-TW.md

## 概述

本文件詳細說明 NetApp ONTAP 儲存外掛所有可用的設定選項。

## 新增儲存

### 透過 CLI (建議方式)

```bash
pvesm add netappontap <storage-id> [OPTIONS]
```

### 透過 storage.cfg

編輯 `/etc/pve/storage.cfg`：

```ini
netappontap: <storage-id>
    <option> <value>
    ...
```

## 必要選項

### ontap-portal

**類型**：string
**必填**：是
**說明**：ONTAP 叢集 (cluster) 或 SVM 管理 IP 位址或主機名稱

```bash
--ontap-portal 192.168.1.100
--ontap-portal ontap.example.com
```

**備註**：
- 請使用管理 LIF 的 IP 位址
- 對於 SVM 層級的使用者，請使用 SVM 管理 LIF
- 固定使用 HTTPS (port 443)

**重要**：請**不要**指向節點管理 LIF (node management LIF)。

請使用**叢集**管理 LIF (cluster management LIF)，SVM 層級的使用者則使用 SVM 管理
LIF。這兩種 LIF 在控制器 takeover 時都會遷移到存活的節點。**節點**管理 LIF 不會
——它屬於某一台特定控制器，該控制器離線時它也跟著離線。

這個影響很容易被忽略，因為資料路徑完全不受影響：

| `ontap-portal` 指向 | 控制器 takeover 時 |
|---|---|
| 叢集／SVM 管理 LIF | LIF 會遷移。API 中斷數秒後自行恢復。 |
| 存活節點的節點管理 LIF | 無影響。 |
| 故障節點的節點管理 LIF | **API 中斷直到 giveback 為止**。multipath 早已完成 I/O 切換，執行中的 VM 仍正常運作，但 Proxmox VE 會把該儲存標示為 `inactive`，且新增／刪除／快照／擴充等操作在整段故障期間都會失敗。 |

確認目前用的是哪一種：

```bash
# 在 ONTAP 上——叢集管理 LIF 的 role/service-policy 為 cluster-mgmt
network interface show -role cluster-mgmt
network interface show -vserver <svm> -service-policy *management*
```

### ontap-svm

**類型**：string
**必填**：是
**說明**：儲存虛擬機器 (Storage Virtual Machine, Vserver) 名稱

```bash
--ontap-svm svm0
--ontap-svm vs_prod
```

**備註**：
- 必須是已啟用 iSCSI 服務的現有 SVM
- API 使用者必須能存取此 SVM

### ontap-aggregate

**類型**：string
**必填**：是
**說明**：建立 volume 時所使用的 aggregate 名稱

```bash
--ontap-aggregate aggr1
--ontap-aggregate aggr_ssd_01
```

**備註**：
- 必須是既有且有可用空間的 aggregate
- 本儲存建立的所有 volume 皆會使用此 aggregate
- 請依效能需求選擇適當的 aggregate

### ontap-username

**類型**：string
**必填**：是
**說明**：ONTAP API 使用者名稱

```bash
--ontap-username pveadmin
--ontap-username admin
```

**備註**：
- 建議建立專用使用者並授予最小必要權限
- 請參閱下方 [ONTAP 使用者設定](#ontap-使用者設定) 章節

### ontap-password

**類型**：string
**必填**：是
**說明**：ONTAP API 密碼

```bash
--ontap-password 'YourSecurePassword'
```

**備註**：
- 請使用單引號以避免特殊字元被 shell 展開
- 自 0.2.28 起，密碼儲存於 `/etc/pve/priv/storage/<storeid>.pw`（權限 `0600`，僅 root 可讀），**不再**寫入 `/etc/pve/storage.cfg`。詳見[憑證處理](#憑證處理)。
- 可隨時以 `pvesm set <storeid> --ontap-password '<新密碼>'` 變更。0.2.28 之前該屬性為 `fixed`，根本無法變更。

## 選填選項

### ontap-protocol

**類型**：enum (iscsi, fc)
**預設值**：iscsi
**說明**：SAN 傳輸協定

```bash
--ontap-protocol iscsi   # iSCSI over Ethernet (預設)
--ontap-protocol fc      # Fibre Channel
```

**iSCSI 模式**：
- 需要 iSCSI initiator (open-iscsi)
- 自動進行 target 探索與登入
- 使用 IQN 識別 initiator

**FC 模式**：
- 需要 FC HBA (Fibre Channel Host Bus Adapter)
- 自動從 FC HBA 取得 WWPN
- 使用 WWPN 識別 initiator
- 無需 target 登入 (由 FC fabric 處理連線)

**備註**：
- 兩種協定皆使用相同的多重路徑 (multipath) 設定
- 兩種協定皆以 WWID 識別裝置
- FC 模式仍需設定 `ontap-portal` 以進行 API 存取

### ontap-ssl-verify

**類型**：boolean (0 或 1)
**預設值**：1
**說明**：是否驗證 ONTAP SSL 憑證

```bash
--ontap-ssl-verify 0   # 關閉驗證
--ontap-ssl-verify 1   # 啟用驗證 (預設)
```

**備註**：
- 若使用自簽憑證，請設為 0
- 正式環境請使用有效憑證並啟用驗證

### ontap-thin

**類型**：boolean (0 或 1)
**預設值**：1
**說明**：是否對 volume 與 LUN 使用精簡佈建 (thin provisioning)

```bash
--ontap-thin 1   # 精簡佈建 (預設)
--ontap-thin 0   # 完整佈建 (thick provisioning)
```

**精簡佈建優點**：
- 節省空間 - 僅使用實際資料所佔空間
- 建立 volume 速度較快
- 可支援超額配置 (overcommitment)

**完整佈建優點**：
- 保證空間配置
- 效能較可預期
- 無空間耗盡風險

### ontap-igroup-mode

**類型**：enum (per-node, shared)
**預設值**：per-node
**說明**：igroup 管理模式

```bash
--ontap-igroup-mode per-node   # 每個 PVE 節點一個 igroup (預設)
--ontap-igroup-mode shared     # 所有節點共用單一 igroup
```

**per-node 模式**：
- 建立 igroup：`pve_{cluster}_{nodename}`
- 每個 PVE 節點擁有獨立的 initiator group
- 存取控制更為精細
- 建議正式環境使用

**shared 模式**：
- 建立 igroup：`pve_{cluster}_shared`
- 所有 PVE 節點共用單一 initiator group
- 管理較為簡單
- 所有節點必須為受信任節點

### ontap-cluster-name

**類型**：string
**預設值**：pve
**說明**：igroup 命名時使用的叢集名稱

```bash
--ontap-cluster-name production
--ontap-cluster-name lab
```

**備註**：
- 用於產生獨特的 igroup 名稱：`pve_{cluster}_{node}`
- 當多個 PVE 叢集共用同一 ONTAP 時特別有用
- 僅允許英數字與底線

### ontap-device-timeout

**類型**：integer
**預設值**：60
**說明**：LUN 映射後等待裝置出現的逾時秒數

```bash
--ontap-device-timeout 60    # 預設：60 秒
--ontap-device-timeout 120   # 儲存網路較慢時可加大
```

**備註**：
- 外掛在映射 LUN 後會等待裝置出現
- 若逾時則作業失敗並回報 "Device did not appear" 錯誤
- 高延遲網路環境建議加大此值
- 開發/測試環境可設較低值

### ontap-portal-probe-timeout

**型別**：integer（0-30）
**預設**：2
**說明**：在 `iscsiadm` discovery/login 之前，先做 TCP 預檢以跳過連不到的 iSCSI portal 的逾時(秒)。設為 `0` 可停用預檢(舊行為)。

```bash
--ontap-portal-probe-timeout 2   # 預設
--ontap-portal-probe-timeout 0   # 停用（僅在極高延遲網路）
```

**備註**：
- 若無此預檢，一個連不到的 LIF 每個會吃掉最多 30s discovery + 60s login，拖住 `activate_storage`／`status`。
- 高延遲或壅塞的儲存網路可加大。

### ontap-status-timeout

**型別**：integer（1-30）
**預設**：5
**說明**：僅供 pvestatd 健康路徑(`activate_storage`／`status`)使用的每次 ONTAP REST 逾時，且不重試。讓退化的 ONTAP(例如 ONTAP／韌體升級時某控制器離線)不會拖住 pvestatd、也不會把同節點其他 netappontap 儲存拖成 `inactive`。

```bash
--ontap-status-timeout 5    # 預設
--ontap-status-timeout 10   # 給「慢但健康」的 ONTAP 多一點容忍
```

**備註**：
- 資料路徑(alloc／free／clone)不受影響，維持原本較長的逾時 + 重試。下一輪約 10s 的 pvestatd 輪詢就是重試，所以這裡不重試不會損失什麼。
- 在重載但健康的 ONTAP 上，若 metadata 查詢偶爾超過此值，儲存可能短暫顯示 `inactive`、下一輪恢復。**執行中的 VM 不受影響**(裝置仍 map 著)。若看到這種閃爍，把此值調大即可。

### ontap-activate-deadline

**型別**：integer（5-120）
**預設**：30
**說明**：`activate_storage` 中 iSCSI discover/login 迴圈的 wall-clock 預算(秒)。一旦超過且已有至少一個 portal 登入成功，剩餘 portal 就延到下次 activation。界定 iSCSI 登入的累積時間，讓單一「連得到卻在登入時 hang」的 portal 不會拖住 pvestatd。

```bash
--ontap-activate-deadline 30   # 預設
--ontap-activate-deadline 60   # 高延遲、多 LIF 的網路
```

**備註**：
- 進行中的 login 絕不中斷，且在尚未有任何路徑時絕不跳過(必須取得至少一條路徑，否則誠實失敗)——所以不會把「慢但連得到」的儲存誤判成 inactive。
- 被跳過的 portal 會在下次 activation 補上；multipath 備援會自我修復。

### ontap-inuse-io-check

**類型**：boolean
**預設**：1（啟用）
**說明**：在刪除一個「裝置**未**對應到本節點」的 volume 之前，先詢問 ONTAP 該 LUN 是否正在傳輸資料，若是則拒絕刪除。

```bash
--ontap-inuse-io-check 1   # 預設
--ontap-inuse-io-check 0   # 關閉跨節點檢查
```

**為什麼需要**：主機端的使用中檢查（掛載、swap、sysfs holders，以及透過 `fuser` 偵測開啟中的檔案描述子）只涵蓋它執行的那一個節點。在共享 SAN 上，正在使用該 LUN 的 guest 可能跑在**別的**節點；而在處理 `pvesm free` 的那個節點上，該 LUN 可能根本沒有對應過去 —— 因此本機沒有任何東西可檢查。這條路徑原本毫無防護：`DELETE /nodes/{node}/storage/{storage}/content/{volume}`，也就是儲存內容檢視中的 **Remove** 按鈕與 `pvesm free`，只做權限檢查就直接刪除。Proxmox VE 本身在該處僅保護 base volume。

**注意事項**：
- 此檢查是**單向的**：偵測到 I/O 才拒絕刪除；沒有 I/O 永遠不會阻擋刪除。閒置的 guest 不會產生 I/O，因此它不可能變成誤擋 —— 更重要的是它不會弄壞 `qm destroy`，因為 `qm destroy` 是在 guest 設定「仍然參照著這些磁碟」的情況下釋放 volume 的。
- 判定依據是**傳輸的位元組數**，而非操作次數。`multipathd` 會對每一個已對應的 LUN 持續發出 TEST UNIT READY，那不會搬移任何資料，但若以操作次數計算，閒置的 LUN 會看起來很忙碌。
- ONTAP 的計數器最多會落後一個統計週期，因此**剛剛**才被停止的 guest 其磁碟仍可能被判定為使用中數秒。重試即可。
- 它只花費數秒，而且只在上述有疑慮的路徑上執行 —— 若裝置有對應到本節點，則以主機端檢查為準。

### ontap-delete-deadline

**類型**：integer（60～1800）
**預設**：300
**說明**：`free_image` 中 volume 刪除重試迴圈的總時間預算（秒）。

```bash
--ontap-delete-deadline 300   # 預設
--ontap-delete-deadline 600   # ONTAP 刪除 volume 確實較慢時
```

**注意事項**：
- `free_image` 執行在 Proxmox VE 的**叢集層級**儲存鎖之內，因此在這裡花掉的時間會阻擋**每一個**節點對該 storage 的配置／釋放操作。
- 單一次 ONTAP volume 刪除本身最久可達約 240 秒（60 秒 HTTP × 2 次重試，加上 120 秒的 job 等待），所以五次重試可能讓該鎖被持有約 20 分鐘。
- 超出預算時會以明確訊息失敗，並指向 `volume clone show` 與 `volume recovery-queue show`，而不是繼續佔住鎖。

### ontap-purge-recovery-queue

**類型**：boolean
**預設**：1（啟用）
**說明**：允許 plugin 在自己**已刪除**的 FlexClone 阻擋快照或 volume 刪除時，把它從 ONTAP 的 volume recovery queue 中 purge 掉。

```bash
--ontap-purge-recovery-queue 1   # 預設
--ontap-purge-recovery-queue 0   # 完全不動 recovery queue，改為回報錯誤
```

**為什麼需要這個選項**：ONTAP 會把已刪除的 volume 保留在 volume recovery queue 中（預設啟用；保留時間由各 SVM 的 `vserver modify -volume-delete-retention-hours` 決定，預設 12 小時）。被該 queue 保留的已刪除 FlexClone **仍然算是其 parent 的 clone**，因此會造成：

- 刪除 parent 的快照失敗，錯誤為 `Snapshot ... has not expired or is locked`
- 刪除 parent volume 失敗，錯誤為 `it has one or more clones`

而且會持續整個保留期，錯誤訊息完全沒有提到這個 queue。實際情境是：銷毀一個 linked clone VM，接著要刪除來源快照，就會失敗長達 12 小時，而且看不出原因。

**注意事項**：
- purge 的範圍**非常窄**。只有在 ONTAP 回報該項目是「目前操作對象」的 clone、它已不是線上 volume、它確實在 recovery queue 中，且名稱符合 plugin 自己的命名規則（`pve_*_<id>` 或 `tmpclone_pve_*_<id>`）時才會移除。**線上**的 clone 只會回報給您處理，絕不 purge；您自己建立的 clone 絕不觸碰。
- 只會 purge 正在阻擋您剛剛要求的那次刪除的項目，因此 recovery queue 在其他所有情況下的保護仍然完整。每次 purge 都會寫入日誌。
- 設為 `0` 時，您會得到可行動的錯誤訊息，指名被 queue 保留的 volume 以及自行清除的指令：
  ```
  volume recovery-queue purge -vserver <svm> -volume <name>
  ```
- 檢視該 queue：在 ONTAP CLI 執行 `volume recovery-queue show`。

### target

**類型**：字串（SVM 的 iSCSI target IQN）
**預設值**：未設定
**版本**：0.2.33 起。只在 `ontap-protocol iscsi` 時有意義。
**說明**：讓 Proxmox VE 9.3 的 SAN 檢視（**節點 > SAN**）知道這個 target 後面的 LUN 屬於這個儲存。這個檢視可以抹除 LUN，也可以在 LUN 上建立 volume group。它判斷 LUN 是否使用中時，會檢查 LVM volume group、各儲存的 `target`、NVMe-oF subsystem 和 LVM base volume；除此之外，只看**那個節點**上有沒有程序以寫入模式開著這顆 LUN。第三方外掛沒有任何方式宣告自己的 LUN。所有在 SAN LUN 上建立 volume group 的操作也只靠同一個檢查：以 base LUN 新增 LVM 儲存（**資料中心 > 儲存 > 新增 > Add Shared LVM**，或 `pvesm add lvm --base`）、**節點 > 磁碟 > LVM** 和 **LVM-Thin > 建立**，以及建立 Ceph OSD。如果 Add Shared LVM 指向 SVM 的 target，清單裡就是本儲存的每一顆 VM 磁碟。設定 `target` 之後，這些操作都會被拒絕，訊息是 `cannot use '<device>' - storage '<storeid>' serves images from this target`（新增 LVM 儲存會更早停下，訊息是 `storage '<storeid>' serves disk images from this target`）。不設定 `target` 時，以下 LUN 都可以被抹除或拿去建立 volume group：

- 這個儲存上所有停機中 guest 的磁碟；
- **執行中** guest 的磁碟，在它沒有執行的每一個節點上都可以抹除，因為 `per-node` igroup 模式會把每顆 LUN 映射到所有節點。

設定 `target` 之後，SAN 檢視會拒絕抹除這些 LUN、拒絕在上面建立 volume group，並顯示這個儲存是它們的擁有者。

```bash
# 要填的 IQN 是 SVM 的 iSCSI target 名稱：
iscsiadm -m session            # 在節點上查；或在 ONTAP 上：vserver iscsi show -vserver <svm>
pvesm set <storeid> --target iqn.1992-08.com.netapp:sn.<serial>:vs.<n>
```

> **請等叢集所有節點都升到 0.2.33 以上再設定 `target`**。`storage.cfg` 是全叢集共用的，0.2.33 之前的外掛不認得這個屬性。還在跑舊版的節點上儲存仍可使用，但每次讀取設定都會印出 `unable to parse value of 'target': unexpected property 'target'`，`pvesm`、`qm` 的輸出裡也會出現。**只要那個節點寫入 `storage.cfg`（`pvesm set` 或在 GUI 修改任何一個儲存），`target` 就會被悄悄拿掉，所有節點上的保護同時消失**。已升級的節點會由下面提到的每日檢查再次回報缺少這個值。

**注意事項**：
- `target` 是 Proxmox VE 內建 iSCSI 儲存類型的屬性。SAN 檢視讀的正是這個名稱，所以本外掛沿用同名屬性。對這個類型的儲存，Proxmox VE 其他地方都不會讀它。
- 它不影響外掛登入或映射 LUN 的方式，那些一律使用 ONTAP 回報的 target 名稱。
- 外掛每天在每個節點上比對一次 SVM 的 target 名稱。值設錯，或在有 SAN 檢視的 Proxmox VE 上沒有設定，都會寫入日誌（syslog 標籤 `pve-storage-netapp`），並附上完整的 `pvesm set` 指令。Proxmox VE 9.0 到 9.2 沒有 SAN 檢視，所以沒設定時不會提示。
- **FC**：FC LUN 沒有 target IQN，SAN 檢視完全無法得知哪些 FC LUN 屬於本外掛。FC 儲存請勿從 SAN 檢視抹除 NETAPP LUN，詳見疑難排解文件。

### 憑證處理

**自 0.2.28 起**，ONTAP API 密碼存放於 `/etc/pve/priv/storage/<storeid>.pw`（權限 `0600`，擁有者 `root`），與其餘儲存設定分開。這與 Proxmox VE 內建的 PBS、CIFS 外掛採用同一個位置與機制。

0.2.28 之前是內嵌於 `/etc/pve/storage.cfg`，該檔權限為 `0640`、擁有者 `root:www-data`，`pveproxy` 讀得到。

#### 從 0.2.28 之前的版本升級

**不會有任何中斷，也不需要任何動作**。外掛會優先讀 priv 檔、找不到才回退讀內嵌值，因此既有儲存運作如常，已升級與尚未升級的節點都一樣。

若要真正把密碼移出 `storage.cfg`，請在**叢集中每個節點都已執行 0.2.28 或更新版本之後**執行：

```bash
pvesm set <storeid> --ontap-password '<密碼>'
```

這道指令會一次完成：寫入 priv 檔，並從 `storage.cfg` 移除明文。

> **請勿在滾動升級途中執行**。`/etc/pve/storage.cfg` 與 `/etc/pve/priv` 都是叢集共用，移除明文會同時對所有節點生效 —— 而還在跑舊版外掛的節點只讀內嵌值，該儲存在那些節點上會停止運作，直到它們升級為止。

基於同樣理由，外掛刻意不做任何自動遷移。

若日後要降版到 0.2.28 之前，請手動把 `ontap-password` 加回 `/etc/pve/storage.cfg`（值可從 `/etc/pve/priv/storage/<storeid>.pw` 取得）—— 舊版程式並不認得 priv 檔。

**請為本外掛建立專用的 ONTAP 帳號**，不要直接使用叢集的 `admin` 帳號：

```
security login create -user-or-group-name pve-plugin -application http \
    -authentication-method password -role vsadmin -vserver <svm>
```

**注意事項**：
- 將該帳號的權限範圍限縮在外掛實際使用的 **SVM**，而非整個叢集。外掛只需要管理該 SVM 內的 volume、LUN、igroup 與快照。
- 在 Proxmox VE 中限制哪些人擁有此 storage 的 `Datastore.Allocate` 權限——正是該權限允許透過 API 讀回儲存設定。
- 輪換憑證的方式：先在 ONTAP 上更新，接著執行 `pvesm set <storeid> --ontap-password '<新密碼>'`。自 0.2.28 起 API client 快取會納入密碼比對，新密碼在下一次呼叫就生效，不必等 5 分鐘的快取逾時。

## 標準 PVE 選項

### content

**類型**：content type 清單
**預設值**：images
**說明**：允許的內容類型

```bash
--content images           # 僅 VM 磁碟映像
--content images,rootdir   # VM 磁碟與容器 rootfs
```

**支援的內容類型**：
- `images` - VM 磁碟映像 (QEMU)
- `rootdir` - 容器根目錄 (LXC)

**不支援**：
- `iso` - ISO 映像 (區塊儲存無法存放檔案)
- `vztmpl` - 容器範本
- `backup` - 備份檔

### shared

**類型**：boolean (0 或 1)
**預設值**：0
**說明**：將儲存標記為叢集共用

```bash
--shared 1   # 共用儲存 (建議)
--shared 0   # 本地儲存
```

**備註**：
- iSCSI SAN 儲存應一律設為 1
- 跨節點線上遷移 (live migration) 必須啟用

### nodes

**類型**：node 清單
**預設值**：所有節點
**說明**：限制儲存僅於特定節點使用

```bash
--nodes pve1,pve2      # 僅可於 pve1 與 pve2 使用
--nodes pve1           # 僅可於 pve1 使用
```

### disable

**類型**：boolean (0 或 1)
**預設值**：0
**說明**：停用此儲存

```bash
--disable 1   # 停用儲存
--disable 0   # 啟用儲存 (預設)
```

## 完整範例

### 最簡設定

```bash
pvesm add netappontap netapp1 \
    --ontap-portal 192.168.1.100 \
    --ontap-svm svm0 \
    --ontap-aggregate aggr1 \
    --ontap-username pveadmin \
    --ontap-password 'Password123' \
    --content images \
    --shared 1
```

### 完整設定

```bash
pvesm add netappontap netapp-prod \
    --ontap-portal ontap-mgmt.example.com \
    --ontap-svm vs_production \
    --ontap-aggregate aggr_ssd_01 \
    --ontap-username pve_api_user \
    --ontap-password 'ComplexP@ssw0rd!' \
    --ontap-ssl-verify 1 \
    --ontap-thin 1 \
    --ontap-igroup-mode per-node \
    --ontap-cluster-name prod \
    --content images \
    --shared 1 \
    --nodes pve1,pve2,pve3
```

### storage.cfg 格式

```ini
netappontap: netapp-prod
    ontap-portal ontap-mgmt.example.com
    ontap-svm vs_production
    ontap-aggregate aggr_ssd_01
    ontap-username pve_api_user
    ontap-password ComplexP@ssw0rd!
    ontap-ssl-verify 1
    ontap-thin 1
    ontap-igroup-mode per-node
    ontap-cluster-name prod
    content images
    shared 1
    nodes pve1,pve2,pve3
```

## ONTAP 使用者設定

### 方案 A：叢集層級帳號 (建議)

若 SVM 沒有專用的管理 LIF，請採用此方案：

```bash
# 在叢集層級建立具 admin 角色的使用者
security login create -user-or-group-name pveadmin \
    -application http \
    -authmethod password \
    -role admin
```

**優點**：
- 設定簡單
- 可透過叢集管理 LIF 運作
- 無需 SVM 管理 LIF

**缺點**：
- 權限範圍較廣 (admin 角色)

### 方案 B：SVM 層級帳號 (權限較受限)

若 SVM 擁有自己的管理 LIF，可採用此方案：

```bash
# 建立具最小必要權限的自訂角色
security login role create -vserver svm0 -role pve_storage \
    -cmddirname "volume" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "lun" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "igroup" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "snapshot" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "vserver iscsi" -access readonly

# 使用自訂角色建立使用者
security login create -vserver svm0 \
    -user-or-group-name pveadmin \
    -application http \
    -authmethod password \
    -role pve_storage
```

**優點**：
- 最小必要權限
- 僅限定於特定 SVM

**缺點**：
- 需要 SVM 管理 LIF (與資料 LIF 分開)
- 設定較為複雜

### 重要：管理 LIF 需求

| 帳號層級 | 需要的管理 LIF | 備註 |
|---------|---------------|------|
| 叢集 (Cluster) | 叢集管理 LIF | 通常已存在 (例如 192.168.1.194) |
| SVM | SVM 管理 LIF | 經常未設定；資料 LIF 無法使用 |

**常見問題**：若建立了 SVM 層級帳號但 SVM 僅有資料 LIF，認證會失敗並顯示 "User is not authorized"。此時請改用叢集層級帳號。

### 驗證權限

```bash
# 叢集層級帳號
security login show -user-or-group-name pveadmin

# SVM 層級帳號
security login role show -vserver svm0 -role pve_storage
security login show -vserver svm0 -user-or-group-name pveadmin
```

## 修改設定

### 更新選項

```bash
# 變更 aggregate
pvesm set netapp1 --ontap-aggregate aggr2

# 變更密碼
pvesm set netapp1 --ontap-password 'NewPassword'

# 關閉 SSL 驗證
pvesm set netapp1 --ontap-ssl-verify 0
```

### 移除選項

```bash
# 移除節點限制
pvesm set netapp1 --delete nodes
```

### 檢視設定

```bash
# 顯示儲存設定
pvesm config netapp1

# 顯示所有儲存
cat /etc/pve/storage.cfg
```

## 設定問題排查

### 測試 ONTAP 連線

```bash
# 測試 API 存取
curl -k -u pveadmin:password https://192.168.1.100/api/cluster

# 預期：回傳包含叢集資訊的 JSON
```

### 檢查儲存狀態

```bash
# 檢查儲存狀態
pvesm status

# 檢查特定儲存
pvesm status -storage netapp1
```

### 驗證設定

```bash
# 嘗試啟用儲存
pvesm set netapp1 --disable 0

# 檢查錯誤訊息
journalctl -xeu pvedaemon | tail -50
```

## 範本 (Template) 支援 (v0.1.5+)

### 範本運作原理

將 VM 轉為範本時 (`qm template <vmid>`)：

1. 外掛會在 ONTAP volume 上建立 `__pve_base__` 快照
2. PVE 將磁碟由 `vm-XXX-disk-X` 更名為 `base-XXX-disk-X`
3. ONTAP FlexVol 名稱維持不變 (兩個名稱對應至同一 volume)
4. `__pve_base__` 快照的作用：
   - 範本標記 (由 `list_images` 偵測)
   - FlexClone linked clone 的基準點

### 範本偵測

`pvesm list` 會以 `base-` 前綴顯示範本 volume：

```
Volid                   Format  Type            Size VMID
netapp1:base-107-disk-0 raw     images    1073741824 107   # 範本
netapp1:vm-100-disk-0   raw     images    1073741824 100   # 一般 VM
```

### 從範本建立 Linked Clone

```bash
# 從範本 107 建立 linked clone
qm clone 107 200 --name "my-clone" --full 0
```

Clone 採用 NetApp FlexClone：
- 瞬間建立 (不複製資料)
- 節省空間 (與父系共用區塊)
- 獨立快照

### 修正 v0.1.5 之前的範本

v0.1.5 之前建立的範本需手動修正：

```bash
# 1. 取得儲存設定與密碼 (0.2.28+ 密碼另存他處)
grep -A10 "netappontap:" /etc/pve/storage.cfg
cat /etc/pve/priv/storage/<storeid>.pw     # 0.2.28 之前：密碼在 storage.cfg 內

# 2. 建立 __pve_base__ 快照 (請替換為實際值)
perl -e '
use lib "/usr/share/perl5";
use PVE::Storage::Custom::NetAppONTAP::API;
my $api = PVE::Storage::Custom::NetAppONTAP::API->new(
    host => "YOUR_ONTAP_IP",
    username => "YOUR_USER",
    password => "YOUR_PASSWORD",
    svm => "YOUR_SVM",
    ssl_verify => 0,
);
$api->snapshot_create("pve_STORAGEID_VMID_disk0", "__pve_base__");
'

# 3. 更新 VM 設定使其使用 base- 前綴
sed -i 's/vm-107-disk-0/base-107-disk-0/g' /etc/pve/qemu-server/107.conf
```

## 安全考量

### 1. 密碼儲存

自 0.2.28 起，密碼儲存於 `/etc/pve/priv/storage/<storeid>.pw`，不再寫入 `/etc/pve/storage.cfg`。Proxmox VE 內建、同樣需要向外部服務認證的外掛（PBS、CIFS）也是這個作法。

**檔案權限**：
```
-rw------- root      /etc/pve/priv/storage/<storeid>.pw   (mode 0600)
-rw-r----- root www-data /etc/pve/storage.cfg              (mode 0640)
```

| 使用者/群組 | 對密碼檔的存取權限 | 原因 |
|------------|-------------------|------|
| root | 讀寫 | 系統管理員 |
| www-data | **無存取** | `pveproxy` 不需要它 —— 所有會呼叫外掛的儲存 API 端點都標示 `protected`，會以 root 在 `pvedaemon` 中執行 |
| 其他使用者 | 無存取 | 由檔案權限保護 |
| 叢集節點 | 以 root 讀取 | 與 `/etc/pve/priv` 其餘內容一樣由 pmxcfs 複寫 |

0.2.28 之前建立的儲存，密碼仍內嵌於 `storage.cfg`，直到執行遷移為止 —— 詳見[憑證處理](#憑證處理)。

**風險評估**：
- 密碼不再暴露給 `www-data` 群組，因此單獨攻陷 `pveproxy` 並不會取得密碼
- 能讀取 `/etc/pve/priv` 者 (root、叢集管理員) 本身已擁有完整系統權限
- ONTAP API 帳號應限制權限，以降低外洩時的影響

**額外強化 (選用)**：

1. **ONTAP 端 IP 限制**：
   ```bash
   # 在 ONTAP CLI 上限制 API 使用者只能從特定 IP 存取
   security login create -vserver svm0 \
       -user-or-group-name pveadmin \
       -application http \
       -authmethod password \
       -role pve_storage \
       -second-authentication-method none

   # 新增 IP 存取政策 (需 ONTAP 9.10+)
   vserver services web access-log config modify \
       -vserver svm0 -access-log-policy <policy>
   ```

2. **網路隔離**：
   - 將 ONTAP 管理 LIF 放置於獨立的管理 VLAN
   - 透過防火牆規則僅允許 PVE 節點存取 port 443

3. **定期輪替密碼**：
   ```bash
   # 在 ONTAP 上更新密碼
   security login password -username pveadmin -vserver svm0

   # 在 PVE 上更新密碼
   pvesm set netapp1 --ontap-password 'NewPassword'
   ```

4. **監控**：
   - 啟用 ONTAP API 存取稽核日誌
   - 監控異常 API 活動

### 2. SSL/TLS

- 固定使用 HTTPS (外掛強制)
- 正式環境請啟用 SSL 驗證
- 盡可能使用有效憑證

```bash
# 啟用 SSL 驗證 (正式環境建議)
pvesm set netapp1 --ontap-ssl-verify 1

# 關閉 (僅開發/實驗環境使用自簽憑證時)
pvesm set netapp1 --ontap-ssl-verify 0
```

**警告**：當 `ontap-ssl-verify` 停用時，外掛會記錄警告訊息。

### 3. API 使用者權限

**建議：建立具最小必要權限的專用角色**

```bash
# 在 ONTAP CLI 上建立自訂角色
security login role create -vserver svm0 -role pve_storage \
    -cmddirname "volume" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "lun" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "igroup" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "snapshot" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "vserver iscsi" -access readonly

# 使用自訂角色建立使用者
security login create -vserver svm0 \
    -user-or-group-name pveadmin \
    -application http \
    -authmethod password \
    -role pve_storage
```

**帳號層級說明**：
- **SVM 層級帳號**：需要 SVM 管理 LIF (與資料 LIF 分開)
- **叢集層級帳號**：可使用叢集管理 LIF，但存取範圍較廣
- 若 SVM 沒有管理 LIF，請改用叢集層級帳號並搭配適當角色

**內建角色參考**：

| 角色 | 層級 | 權限 |
|------|------|------|
| admin | 叢集 | 完整存取 (建議避免使用) |
| vsadmin-volume | SVM | Volume/LUN/Snapshot 操作 (建議) |
| vsadmin | SVM | 完整 SVM 管理 |
| readonly | 皆可 | 唯讀存取 (本外掛無法使用) |

### 4. 網路安全

- 使用專用管理網路進行 ONTAP API 存取
- 將 iSCSI/FC 資料網路與管理網路分離
- 考慮設定防火牆規則：

```bash
# 範例：僅允許 PVE 節點連線 ONTAP API
iptables -A OUTPUT -d <ontap-mgmt-ip> -p tcp --dport 443 -j ACCEPT
```

**網路架構範例**：
```
┌─────────────┐     管理網路 (VLAN 10)              ┌─────────────┐
│   PVE Node  │──────────── 192.168.1.0/24 ──────────│ ONTAP Mgmt  │
│  (pc-pve1)  │                                       │    LIF      │
└─────────────┘                                       └─────────────┘
       │
       │            iSCSI/FC 資料網路 (VLAN 20)
       └─────────────── 10.0.0.0/24 ──────────────────┌─────────────┐
                                                      │ ONTAP Data  │
                                                      │    LIF      │
                                                      └─────────────┘
```

---

## 多重路徑 (Multipath) 設定

### 自動設定 (全新安裝)

若系統**尚未**存在 NetApp 多重路徑設定，安裝外掛時會自動於 `/etc/multipath.conf` 加入安全預設值，無須手動處理。

### 既有多重路徑設定 (手動處理)

若 `/etc/multipath.conf` 已存在 NetApp 多重路徑設定 (例如先前手動設定 iSCSI 時留下的)，外掛**不會**自動修改。若設定需要更新，安裝過程中會顯示警告。

### 關鍵設定

以下多重路徑設定直接影響系統穩定性。錯誤設定可能導致 NetApp LUN 被刪除或無法使用時，**整個 PVE 節點失去回應**。

#### no_path_retry (關鍵)

控制 LUN 的**所有**路徑失效時的行為 (例如 LUN 被刪除、網路中斷、ONTAP failover)。

| 值 | 行為 | 風險 |
|----|------|------|
| `queue` | I/O **無限期**排隊 | **危險** - 任何存取此裝置的程序會永久 hang 住，PVE 節點失去回應，連 `kill -9` 也無法終止，只能重開機恢復。 |
| `30` | I/O 排隊約 150 秒後失敗 | **建議值** - 預留足夠時間讓 ONTAP failover 完成，同時避免永久卡住。 |
| `fail` | I/O 立即失敗 | 過於激進 - 正常 failover 亦會引發不必要的錯誤。 |

**建議值**：`no_path_retry 30`

若現行設定為 `no_path_retry queue` 或有 `features "... queue_if_no_path ..."`，請修正為：

```
# 修改前 (危險)：
no_path_retry           queue
features "3 queue_if_no_path pg_init_retries 50"

# 修改後 (安全)：
no_path_retry           30
features "2 pg_init_retries 50"
```

#### dev_loss_tmo

控制當傳輸層 (iSCSI session) 回報裝置遺失後，核心仍保留該 SCSI 裝置的時間。

| 值 | 行為 | 風險 |
|----|------|------|
| `infinity` | 裝置**永不**移除 | **危險** - 已刪除 LUN 的殘留 SCSI 裝置永遠不會清除，會持續產生 I/O 錯誤。 |
| `60` | 裝置於 60 秒後移除 | **建議值** - 預留時間處理暫時性故障，同時清除失效裝置。 |

**建議值**：`dev_loss_tmo 60`

#### fast_io_fail_tmo

控制當傳輸層回報錯誤時，路徑被標記為失效的速度。

**建議值**：`fast_io_fail_tmo 5`

### NetApp 建議的 multipath.conf

```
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
```

### queue_if_no_path 為何危險

當 ONTAP 端刪除 LUN，而 PVE 仍維持 iSCSI session 時：

1. ONTAP 已移除 LUN，但主機仍保留 SCSI 裝置項目
2. 任何接觸該殘留裝置的程序皆會觸發 I/O 要求
3. 搭配 `queue_if_no_path` 時，核心會**無限期**將該 I/O 排隊
4. 該程序進入不可中斷睡眠狀態 (D state)，無法被終止
5. PVE 定期輪詢儲存狀態，會觸及該殘留裝置
6. PVE daemon 進入 D state，整個節點失去回應
7. 只能重開機才能恢復

採用 `no_path_retry 30` 後，I/O 會重試約 150 秒後**以錯誤失敗**。程序會收到可處理的 I/O 錯誤，而不會永久 hang 住，同時預留足夠時間讓 ONTAP failover 完成。

### 套用變更

編輯 `/etc/multipath.conf` 之後：

```bash
# 重啟 multipathd 以套用新設定並清除殘留 map
# 重要：請使用 'restart'，不要用 'reload'。
# 'reload' 只會重新讀取設定檔，並不會移除既有的殘留多重路徑 map。
# 已刪除 LUN 的殘留 map 會持續存在直到 restart。
systemctl restart multipathd

# 驗證新設定已生效
multipathd show config local

# 驗證沒有殘留 map
multipath -ll
```

> **為何不用 `reload`**？`systemctl reload multipathd` 只會命令 daemon 重新解析 `/etc/multipath.conf`。新設定僅套用於 *未來* 建立的裝置，**不會**清除既有的多重路徑 map。若系統已有已刪除 LUN 的殘留 map (例如 dm-X 裝置所有路徑顯示為 "failed faulty")，`reload` 並不會移除它們。請使用 `restart`。

### 與既有儲存共存

若系統存在多個使用多重路徑的儲存 (例如既有 NetApp iSCSI 加上本外掛)，外掛會：

- **不修改**既有的 multipath.conf
- 共用相同的 multipath daemon 與 iSCSI 基礎架構
- 以裝置層級過濾 (vendor "NETAPP") 套用其多重路徑設定

若在**同一 SVM**上設定多個外掛儲存項目，請使用不同的 `ontap-cluster-name` 值以避免 igroup 衝突：

```bash
pvesm add netappontap storage-prod --ontap-cluster-name pve-prod ...
pvesm add netappontap storage-dev  --ontap-cluster-name pve-dev ...
```

### 混合環境：手動 iSCSI LVM 與本外掛並存

常見情境：PVE 節點已使用手動設定的 iSCSI (例如 PVE 內建的 "iSCSI" 或 "LVM on iSCSI" 儲存類型)，同時也安裝本外掛以使用額外的 NetApp 儲存。**本外掛完全支援此設定，但必須遵守以下關鍵規則**：

**應該做**：
- 升級至 **v0.2.2 或更新版本** - 自動 orphan 清除會安全地處理本外掛的殘留裝置，不會影響手動設定的儲存。
- 讓外掛完全管理其自有 LUN。
- 若需手動清除，僅針對特定 WWID 進行 flush：`multipath -f <wwid>`。

**不要做**：
- **絕對不要使用 `multipath -F` (大寫 F)**。此指令會清除系統上所有未使用的多重路徑 map，包含手動設定的 iSCSI LVM (若當下無 I/O 活動)。恢復時需執行 `systemctl reload multipathd` 或 `iscsiadm -m session --rescan`。
- 不要 flush 不熟悉的 WWID - 這些可能屬於手動設定的儲存。

**為何 v0.2.2 在混合環境中安全**：

外掛會在 `/var/lib/pve-storage-netapp/<storeid>-wwids.json` 維護每個儲存的 WWID 追蹤檔。只會紀錄本外掛 `path()` 呼叫所涉及的 WWID (亦即透過 `pvesm alloc` 或 `qm` 操作本外掛儲存所建立的 LUN)。當 orphan 清除執行時 (於 `status()` 輪詢期間)，只會比對追蹤檔中的 WWID 與 ONTAP LUN 清單。手動 iSCSI 設定的 WWID 絕對不會出現在追蹤檔中，因此**絕不會**被自動清除處理到。

**將 `multipath -F` 與手動 LVM iSCSI 混用時的症狀**：

| 症狀 | 原因 | 解法 |
|------|------|------|
| 某節點上沒有 VM 在使用時，執行 `multipath -F` 後手動 iSCSI LVM 從 PVE 中消失 | `multipath -F` 清除了閒置 map | `systemctl reload multipathd` 或 `iscsiadm -m session --rescan` |
| 將 VM 遷移至該節點失敗或 LVM 仍不存在 | PVE LVM 外掛不會自動重新掃描 multipath | 同上 |
| 本外掛儲存正常，手動儲存故障 | `multipath -F` 只影響未使用的 map，本外掛的使用中 map 未受影響 | 同上 |

結論：**升級至 v0.2.2 之後，不要再執行 `multipath -F`**。外掛會自動且安全地處理自身清除工作。

## ONTAP HA 配置最佳實踐

正式環境部署時，請設定 ONTAP SVM 使其能在 controller 故障時不中斷 I/O。

### 最低需求：2 個 iSCSI LIF 分散在不同 controller

單一 iSCSI LIF 是單點故障。**iSCSI / SAN LIF 在 takeover 時不會自動遷移到 partner controller**，只有 NAS LIF 才會自動 failover。若只有一個 iSCSI LIF 且該 controller 故障，所有 I/O 會停止直到 controller 恢復。冗餘必須由「多個 LIF 分散在兩個 controller 上」加上「host 端 multipath (MPIO) 透過 ALUA 切換路徑」來達成。

當外掛偵測到 SVM 的 iSCSI LIF 少於 2 個，或全部 LIF 都在同一個 home node 時，會發出 syslog WARNING：

```
WARNING: Storage 'netapp1' SVM has only 1 iSCSI LIF -- no path redundancy. ...
WARNING: Storage 'netapp1' SVM has 2 iSCSI LIFs but all share home_node 'node-01'. ...
```

每台節點每 24 小時檢查一次。自 0.2.32 起，查到有問題時會在 1 小時後再查一次，仍有問題才回報；因此 ONTAP 升級或韌體更新期間控制器重開（此時 ONTAP 可能只列出還活著那台的 LIF）不會再觸發這個警告。你看到的警告都已經確認過兩次、間隔至少 1 小時，訊息中也會註明（「Seen on two checks at least 60 minutes apart」）。

### 建議的 LIF 配置

雙 controller HA pair 的建議：

| LIF | Home node | Home port |
|-----|-----------|-----------|
| iscsi_lif1 | node-01 | e0a |
| iscsi_lif2 | node-02 | e0a |
| iscsi_lif3 | node-01 | e0b |
| iscsi_lif4 | node-02 | e0b |

共 4 條路徑。失去任一元件（controller、port、cable、switch）仍至少有 2 條路徑。

### 驗證設定

```bash
# 在 ONTAP CLI
network interface show -vserver <svm> -services data_iscsi
# 預期：2+ 個 LIF，分散在不同 home-node

# 檢查 LIF 目前位置與 failover 設定
network interface show -vserver <svm> \
    -fields failover-policy,home-node,current-node
# 所有 LIF 應該都在自己的 home-node（沒有近期的 failover 殘留）
```

### Host 端 multipath 設定

在每個 Proxmox VE 節點上，multipath 必須能看到所有 LIF：

```bash
multipath -ll | grep -A6 NETAPP
```

每個 LUN 應該顯示來自所有 LIF 的路徑：

```
3600a09807770457a795d2f314b58524a dm-9 NETAPP,LUN C-Mode
size=10G features='3 queue_if_no_path pg_init_retries 50' hwhandler='1 alua' wp=rw
`-+- policy='queue-length 0' prio=50 status=enabled
  |- 4:0:0:0 sda 8:0   active ready running
  |- 5:0:0:0 sdb 8:16  active ready running
  |- 6:0:0:0 sdc 8:32  active ready running
  `- 7:0:0:0 sdd 8:48  active ready running
```

若路徑數少於 LIF 數，對每個 LIF 執行 iSCSI discovery 和 login：

```bash
for lif in 192.168.1.101 192.168.1.102 192.168.1.103 192.168.1.104; do
    iscsiadm -m discovery -t st -p $lif
    iscsiadm -m node -p $lif --login 2>/dev/null
done
```

### LUN reservation timeout

針對 HA failover 場景，將 LUN reservation 逾時從 ONTAP 預設（60 秒）縮短為 30 秒：

```
# 在 ONTAP CLI
vserver iscsi reservation modify -vserver <svm> -timeout 30
```

節點故障後，VM 在健康節點上可以提早 30 秒重啟。低於 20 秒不建議（暫時性網路抖動可能誤觸 cleanup）。

### ONTAP controller takeover / giveback 時會發生什麼

iSCSI / SAN LIF 在 takeover 時**不會自動遷移**。路徑切換是由 host 端 MPIO 透過 ALUA 路徑優先權處理。當某個 controller 故障（或被 takeover），該 controller 上的 LIF 會離線；活著的 controller 上的 LIF 繼續服務 I/O。一般 takeover 和 giveback 切換時間都**小於 10 秒**。

外掛的 `status()` 在切換期間可能短暫 timeout。流程：

> 這裡的「短暫」前提是 `ontap-portal` 指向**會遷移的管理 LIF**——叢集管理 LIF 或
> SVM 管理 LIF。若指向的是故障那台控制器的**節點**管理 LIF，REST API 會一直無法
> 存取直到 giveback，即使 I/O 早已完成切換，該儲存仍會在整段故障期間維持
> `inactive`。詳見「必要選項」中的 `ontap-portal` 段落。

1. Controller A 故障，A 上的 LIF 變得無法存取
2. Multipath kernel module 將通往 A 的路徑標記為 `failed faulty`
3. I/O 繼續走通往 B 的剩餘路徑（與外掛無關）
4. ALUA group 狀態更新：B 上的路徑變成 active/optimized
5. takeover 完成後（< 10 秒），I/O 完全由活著的 controller 服務
6. giveback 時 A 回來，同樣 < 10 秒切換窗口

外掛持續失敗超過 30 秒後，會發出 syslog ERROR 給監控系統：

```
Storage 'netapp1' unreachable for ~30s (failure count: 3)
```

儲存恢復連線時，外掛會發出恢復訊息：

```
Storage 'netapp1' reachable again after N consecutive failures (~Ns outage)
```

## 致謝

特別感謝 **NetApp** 慷慨提供開發與測試環境，使本專案得以順利完成。

我們特別感謝 **NetApp 原廠**協助提供開發測試環境，使本專案得以順利完成。
