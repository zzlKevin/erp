# Sunlike ERP · AI 协作上下文包 v2.4
> 环境：天心 Sunlike2004 ERP / SQL Server / 库 DB_003。
> 回答前先读完；与现场数据冲突时以现场为准，但必须指出冲突点。
> **检索不到上下文包正文时，先说明"读不到 §x"并请用户贴原文，禁止用外部文档/通用知识补位后下结论**；
> 外部资料只用于补字典未载项；与 §2/§4 冲突时以现场+本包为准，并标出冲突点。

## 1. 表命名规则（全系统通用）
- `MF_xx`=单据表头，`TF_xx`=单据明细；单号 `xx_NO`，单据身份 `xx_ID`，明细行号 `ITM`
- `PRDT`=存货档案（mob_id/idx1/use_prdmark；**无 PRD_MARK 列，特性值串不落在存货档案上，见 §4.6**；**KND 货品大类：1商品 2制成品 3半成品 4原料 5物料 6下脚品 7包装物 A人工 B费用 C外包**），`PRDT1`=库存表（wh+prd_mark+qty）

## 2. 核心表字典
| 业务 | 表 | 关键点 |
|---|---|---|
| **特征代号/档案清单** | **PRD_MARK** | `MOB_ID`=特征代号（如 c31，直接关联 `PRDT.MOB_ID`）； `PRD_MARK`=档案清单（分号分隔，如 `S3;S4`，**顺序决定各段位置** §4.1）。⚠️ 此表的 `PRD_MARK` 列是**档案名清单**，不是特性值串，；`PRDT` **没有** PRD_MARK 列（§4.6） 查"品号→特征代号→清单"见 §12 |
| 制令单 | MF_MO/TF_MO | tf_mo.qty=已领量（领料单**审核后**回写）；close_id 结案 |
| 缴库单 | MF_MM0/TF_MM0 | **tf_mm0.wh=实际入仓仓**；数量=isnull(qty,0)-isnull(qty_rtn,0) |
| 订单/采购单 | MF_POS/TF_POS | **SO/PO/SR 同表**（实查 os_id：PO 97,328 行 / SO 57,686 行 / SR 仅 10 行；**MF_POS 与 TF_POS 都有 OS_ID 列**，过滤/JOIN 两表都可带），单号都在 os_no；sal_no=业务员；qty_ps=已出货 |
| 托工单 | MF_TW/TF_TW(+MF_TW_Z.u_mark) | **mf_tw.mrp_no=父货品编码**（不是单号）；prd_mark=表头特性；**MF_TW_Z.u_mark='T'=不自动更新特性**（勾选后 tw_a12 跳过，§4.5） |
| MRP | TF_MP1(需求)→TF_MP2(采购建议)→TF_MP3(自制/托工建议) | 转单只**复制**MP1特性不计算；MP2行内自带父货品信息 |
| 仓库主档 | MY_WH | WH=仓库编码（**字符串层级码**，子仓用小数点：101.01/8.05/106.01，比较前 trim）；NAME；**UP_WH=上级仓**；STOP_DD=停用日期（**不拦截**）；DEP=部门。属性列实查：ISIOWH/ISYL 全为 F（含义待查字典）；CHK_WH='T' 仅 106.01 虚拟仓（疑=虚仓标志）；ATTRIB 106/106.01/108='1'、8='3' |
| 未审核库存 | SH_PRDT1 | 未审核商品分仓库（WH+PRD_NO+PRD_MARK+BAT_NO）；现存量口径 QTY_UNSH=QTY−QTY_OUT，另有 QTY_MIN/ON_WAY/ON_PRC/ON_RSV/ON_ODR/LRN/BRW 等 *_UNSH 系列 |
| 权限资料 | SPC_PSWD | USR+CTRL_ID+SPC_ID(**逗号串**)+REM；按 CTRL_ID 区分权限类别（常用项见 §2.3，完整清单400+项已导出） |
| 客户档案 | CUST | CUS_NO；**SAL=负责业务员代号**；NAME |
| 中类/厂牌 | INDX / MARK | IDX_NO+NAME（中类，PRDT.IDX1 关联）；MARK_NO（厂牌，PRDT.MRK） |
| 条码 | PRDT_BARCODE | 按 货品+特性 取 BAR_CODE，无则用 PRDT.BAR_CODE |
| 待分析订单 | TF_MP0 | MRP 分析前订单暂存：SO_ID/SO_NO/EST_ITM/PRD_NO/PRD_MARK/QTY/EST_DD |
| **官方数据字典** | **SunSystem..DICT_TAB / DICT_FLD** | 表名→中文名；表名.字段→中文名/类型/长度/主键。**表名带 .DB 后缀**（如 'MF_MO.DB'）。查字段：`SELECT FLD_NAME,NOTE,FLD_TYPE,FLD_LEN,ISPK FROM SunSystem..DICT_FLD WHERE TAB_NAME='MF_MO.DB' ORDER BY FLD_NO`；查表：`SELECT TAB_NAME,TAB_TITLE FROM SunSystem..DICT_TAB WHERE TAB_TITLE LIKE '%制令%'`；按中文名反查表/字段：`WHERE NOTE LIKE '%已领%'`。注意：字典标注未必等于实际使用（§10.19）| 单据表头通用 | MF_PSS/MF_ML/MF_IJ | 表头均含 USR/CHK_MAN/CANCEL_ID/CLS_DATE/DEP/SAL_NO/CUS_NO/BIL_TYPE；MF_ML 另有 MO_NO=来源制令单、MM_NO+MM_ITM=缴库单关联、WH_MTL；MF_PSS 的 OS_ID/OS_NO=原单(退回类单据指回原单)；**PS_ID='SA' 销货单例外**（已验证）：主表 OS_NO=出库单号、子表 OS_NO=受订单号。⚠️ OS_ID 同名不同义：MF_POS.OS_ID=单据类别(PO/SO/SR)、MF_PSS.OS_ID=原单类别 |
| 单别实查（DB_003） | MF_PSS.PS_ID | 2026-12 实查分组共 6 种：PC 进货/PB 进货退回/PD 进货折让/SA 销货/SB 销货退回/SD 销货折让；SA=销货单（未结案报表在用）；PC 样例：cu_so_no='SO250424015（OSJ2502018V）WW/2025-27'、cu_so_mc='出口-26025'、QRDZ='T'（出口业务） |
| 业务员主档 | SALM | SAL_NO（键）/NAME=业务名称；MF_PSS.SAL_NO 关联此键（销货单报表"业务名称"来源） |
| 销货单头补充表 | MF_PSS_Z | CU_SO_NO=生产任务单号（所有 _Z 扩展表同口径：第三方系统单号，≠mo_no，报表/查询高频字段）；按 PS_NO 关联 MF_PSS（是否另有 PS_ID 待现场确认，若有则 join 加 PS_ID 防串单） |
| 销货单 OS_NO 口径 | MF_PSS / TF_PSS | ★已验证(2026-12-24 数据核对，**仅 PS_ID='SA' 时成立**)：主表 a.OS_NO=出库单号、子表 b.OS_NO=受订单号；其它单别仍为"原单"口径 |
| 应收应付凭单 ★ <!-- patch:v2.0:sec2 --> | **MF_ARP**（**只有表头、无 TF_ARP**；MF_AREP/TF_AREP 为空表未用） | BIL_ID=**来源单别**（2026-12 实查 11 种：SA 4852/SB 79/SD 10 销货侧、PC 2973/PB 48/PD 261 进货侧、TB 770/TC 142 托工缴回/退回、ER 719/EP 837 其它收入/支出、LP 5992 含义待查 DICT_TAB），BIL_NO=来源单号；**一单一行**（BIL_ITM 全 NULL，4931 行=4931 单）；ARP_NO=`AR`（应收侧 SA/SB/SD/ER）或 `AP`（应付侧）+YYMMDD+3 位流水（AR261224008 / AP261221002）；主键 (ARP_ID,OPN_ID,ARP_NO)，ARP_ID='1'/OPN_ID='2' 恒定；无触发器。金额列=**本位币**：AMTN 含税 / AMTN_NET 未税 / TAX 税额，AMT=原币（人民币单 0 或 NULL）；AMTN_RCV·AMT_RCV 已收、AMTN_RSV·AMT_RSV 预收、AMTN_DIS 折让、RP_DD 结案日（恰=CLOSE_ID='T' 的 113 行）、CLOSE_ID（'T' 已结案 / NULL 未结 4402 / 'F' 416 来源不明）、BAT_NO 恒 ''、CHECK_MAN 全库 NULL 未用、USR_NO 制单人、SYS_DATE、PAY_DD/CHK_DD/PAY_REM/BIL_TYPE/ZHANG_ID |
| 销货单↔应收关联与金额口径 ★（2026-12-24，4857 张配对验证） | MF_PSS ↔ MF_ARP | 正向 `MF_ARP.BIL_NO=MF_PSS.PS_NO AND MF_ARP.BIL_ID=MF_PSS.PS_ID`；回写 `MF_PSS.ARP_NO/ARP_DD` → `MF_ARP.ARP_NO=MF_PSS.ARP_NO`；**判“有无应收”两者取 OR**。MF_ARP 抄自 MF_PSS 且 100% 一致：CUS_NO/SAL_NO/CUR_ID/EXC_RTO/PAY_DD/CHK_DD/BIL_TYPE/PAY_REM/ZHANG_ID；BIL_DD=ARP_DD 4560 / =PS_DD 4477（重叠）→ 用 `COALESCE(ARP_DD,PS_DD)`；CHECK_MAN≠CHK_MAN、BAT_NO≠单号。**AMTN=SUM(TF_PSS.AMT)、AMTN_NET=SUM(AMT)−SUM(TAX)、TAX=SUM(TF_PSS.TAX)**；人民币单 AMT=0（4328/4499）；外币单 AMT=原币合计、本位币列=原币×EXC_RTO（355/358，余为舍入）；**SB 销退应收=负数**（79/79=−子表合计）；固定 ARP_ID '1' / OPN_ID '2' / BIL_ITM NULL / ISMULTCUS NULL / BAT_NO '' |
| 销货单立帐栏位 | MF_PSS | ZHANG_ID 立帐方式（1 单张立帐[√] 2 不立帐 3 收到发票才立帐；**=2/3 的单没有应收属正常**；2026 年 SA 立帐1 6073/立帐3 5，SB 立帐1 86）；ARP_NO/ARP_DD 应收回写；CHK_FULL_PAY 全额收款标志；PAY_DD/CHK_DD/PAY_MTH/PAY_DAYS/CHK_DAYS/PAY_REM 付款条件；BIL_TYPE 结帐类别（ARP 实查 01 2449/07 890/09 381/05 375/06 236/10 209/04 272…）；RP_NO；AMTN_IRP/AMT_IRP/TAX_IRP/AMTN_NET_IRP 发票列；制单人=**USR**、审核人=CHK_MAN（MF_ARP 为 USR_NO / CHECK_MAN） |
| 销货明细金额口径 ★ | TF_PSS | 税额列名=**TAX**（无 TAX_MNY）；**AMT=含税金额**（应税内含存法，TAX 为倒算的内含税额），未税=AMT−TAX，**`AMT+TAX` 是错的（多算 10%~13%）**；AMTN 列实查为空、不可用。验证：MF_ARP.AMTN_NET×(1+税率)=AMTN 对 10%/13%/4.5% 整除成立；汇总按 `PS_NO+PS_ID`（§10.29） |
| 2026-12-24 应收缺口事件 | MF_ARP / MF_ARP_BAK_20261224 | ARP_NO **AR260102001～AR260319017**（2026-01-02～03-19 立帐：SA 1001 + SB 9 张，本位币含税 SA 31,873,650.30 / SB −37,577.17；其中外币 79、零金额 154）整段丢失——单号仍回写在 MF_PSS.ARP_NO、无冲销记录、CHK_FULL_PAY 全空、库内 TF_PSS_ARP/TF_GK_ARP/TF_CLS 无可恢复源 → 已按 §12 脚本手工重建（REM='MANUAL REBUILD 2026-12-24: …'），补后 SA 5853 / SB 88 行；备份表 MF_ARP_BAK_20261224（丢失后基线，不含该段）。另：MF_ARP 中 SA 最早 BIL_DD=2025-03-21、SB 2025-10-28 → 更早销货单无应收记录，去向待查（归档/清档？）；系统会为零金额单生成应收（SA 零金额行 809）→ 161 张“已审核·零金额·ARP_NO 空”的 SA 属从未立帐，低优先级 |
| 计划生产单 <!-- patch:v2.1:sec2 --> | MF_JH/TF_JH | **JH=计划生产单**：企业按产能/预测（也可按客户订单）制定的生产计划，与 MRP 独立；TF_MP1 中 SO_NO 含 'JH' 的需求行由 A1_12 从 TF_JH 取父货品特性（§6） |
| 表头扩展字段表 ★ | MF_xx_Z（MF_PSS_Z / MF_POS_Z / MF_TW_Z / MF_MO_Z…） | 单据表头的**扩展字段表**（自定义字段），按单号与表头关联（MF_PSS_Z 按 PS_NO；MF_POS_Z 实查列：OS_ID/OS_NO/cu_so_no/cu_so_mc/cu_so_name/item_name/SO_MARK/CU_SO_MO/dzpay_typeid/xmmc/cd/azfs/cs/hmp/xmp/pwt/zws/KHLY/DW/SFX/AFTER_NO/XKH/ZBQ/FPLX）；字段定义用 `select * from FACE_FLD where table_name = '表名'` 阅读。⚠️ **所有扩展表的 cu_so_no 都是生产任务单号**（第三方系统单号，≠mo_no），是报表/查询高频字段。开关：MF_TW_Z.u_mark='T'（托工单不自动更新特性）、MF_MO_Z.mark_y='T'（制令单不自动更新特性）→ 触发器读到即跳过，特性可能被人手改错（§4.5） |
| 生产通知单 ★ <!-- patch:v2.2:sec2 --> | MF_TZ/TF_TZ | MF_TZ（程序代号 MRPTZ）**一制程一行**：TZ_NO 通知单号、TZ_DD 日期、MO_NO 制令单号、MRP_NO 成品货号、PRD_MARK 特性、UNIT、**ZC_NO 制程代号**（→ZC_NO 档案取工序名）、ZC_ITM 加工顺序、ZC_NO_UP/ZC_NO_DN 承上/转下制程、**DEP=机台**（不是部门）、BIL_ID/BIL_NO 来源（通常 MO+制令单号）、SO_NO、QTY 应生产量、**QTY_FIN 产出量**、**QTY_LOST 损耗量**、QTY_PRC 在制量、QTY_CHK 合格量、QTY_MV 转移量、QTY_RK 已入库量、QTY_ML 已领料成品数、CLOSE_ID 结案否、**TR_NO 异常单号**、CHK_ID 需检验、MV_ID 需转移。TF_TZ 为通知单身料明细（PRD_NO/WH/QTY_RSV 应发/QTY_RTN 已领），与日报无关 |
| 生产日报表 ★ | MF_WR/TF_WR | 程序代号 MRPEG。MF_WR 表头：WR_NO、WR_DD 生产日报日期、DEP 机台、GRP_ID 班别、USR_NO 经办、USR 制单、CHK_MAN 审核、CANCEL_ID。TF_WR 表身**一行=一张通知单的一次报工**（WR_NO+ITM）：TZ_NO 通知单号、MO_NO、ZC_NO 制程、PRD_NO/PRD_MARK、UNIT、**QTY 应生产量、QTY_FIN 生产量、QTY_LOST 不合格量（=报废+返工，§8）**、QTY_PASS/QTY_NOTPASS 制程合格/不合格量、QTY_TIME_CNT 有效机时、TIME_USED 耗用工时、USR_NO 经办人（合格量可按不同经办人拆成多行）、**TR_NO 异常通知单号**、TZ_NO2 转移至单据、SCM_USR 确认人、REM 备注。⚠️ 一张通知单可对应**多行**日报 → 统计必须 GROUP BY TZ_NO，直接 JOIN 不汇总会重复计数 |
| 异常通知单 ★ | TZERR | 程序代号 MRPTR（无 MF_/TF_ 前缀，单表）。TR_NO 异常单号、TR_DD 日期、TZ_NO 生产通知单号、MO_NO、ZC_NO、MRP_NO/PRD_MARK、**QTY 异常数量（=不合格量）**、SPC_NO 异常原因、PRC_AD 建议处理、**PRC_ID 处理方式（1 强制入库 / 2 报废入库 / 3 重开工序工单 / 4 重开生产子工单 / 5 PASS / 6 重开委外子工单）**、**PRC_ID2 报废/强制缴库处理选择**、BIL_BUILD/BIL_BUILD2 产生的单据一/二（回写）、**WH2 入库仓库**（⚠️ 不是 WH 列）、PRD_NO2/PRD_MARK2/BAT_NO2 入库货品信息、CLOSE_ID 处理否、USR_NO/USR/CHK_MAN、BIL_ID/BIL_NO 来源。与日报的关联：`TF_WR.TR_NO = TZERR.TR_NO`（日报"异常单号"栏） |
| 仓库主档补充 | MY_WH | **INVALID=废品仓否（'T' 报废仓 / 'F' 或 NULL 否）**；官方接口文档称仓库表为 MF_WH，**本库实际为 MY_WH**（WH+NAME+UP_WH+INVALID+STOP_DD）。§8 仓库角色中的 6 不良品 / 7 报废是否报废仓以 INVALID 实查为准 |
| BOM 表头 | MF_BOM | BOM_NO（=母件代号+'->'+版本，**无 MRP_NO 列**）；PRD_NO 母件代号 / PRD_MARK 货品特征 / NAME 母件名称；**PF_NO 版本——正式账套实查 170 个表头全 NULL，版本号实际在 BOM_NO 的 '->' 后缀（§10.38）**；WH_NO 仓号（→MY_WH.WH）；UNIT/QTY 单位/数量；VALID_DD/END_DD 生效日期/截止日期；CHK_MAN 审核注记；SPC 成品规格；CANCEL_ID 作废（查询加 ISNULL(CANCEL_ID,'')=''）；MOB_ID；REM 备注 |
| BOM 表身 | TF_BOM | BOM_NO+ITM 项次；PRD_NO 子件代号 / PRD_MARK 货品特征 / NAME 子件名称；ID_NO 节点号（多阶展开优先用 SP_LOCATEBOM_NO 族，§5.1）；WH_NO 仓号；UNIT/QTY/QTY_BAS 单位/数量/基数；LOS_RTO 损耗率（**无 QTY_LOST 列**：损耗量=QTY×LOS_RTO，单位标准用量=QTY/QTY_BAS/MF_BOM.QTY）；TW_ID 是否托外；ZC_NO 制程号码；END_DD 终止有效日；REM 摘要。**正式账套实查：820 系列 C 级白胚 170 个表头全部无表身（§10.39）** |
| BOM 表头扩展 | MF_BOM_Z | 按 BOM_NO 关联、一对一（实查命中 1796/1796；全表 50,256 行）；在用字段 PRD_DSC_BM 产品描述 / bom_need 产品分析需要 / MO_ML 领料缴库（F_qty 脚数量、h_qty 扶手数量、F_PRICE A脚单价、H_PRICE A扶手单价基本未用）；**`_Z` 表不在 DICT_FLD，字段定义用 `select * from FACE_FLD where table_name = 'MF_BOM_Z'`（§10.41）** |

### 2.1 单据ID对照表（★多单据共用一表，查询/统计必须带单据ID过滤）
- 各表"本单据ID"字段名**互不相同**：MF_POS→**OS_ID**(PO采购/SO受订/SR受订退回)；MF_PSS→**PS_ID**(PC进货/PB进货退回/PD进货折让/SA销货/SB销货退回/SD销货折让，共 6 种)；MF_ML→**MLID**(ML生产领料/M2生产退料/M3生产补料/M4托工领料/M5托工退料/M6托工补料)；MF_IJ→**IJ_ID**(IJ库存调整/XA生产领料调整/XB非生产领料/XC成品缴库调整/XD生产退料调整/XE非生产退料/XF报废入废品仓/XJ库存报废)；MF_SQD→WS报废申请/SW非生产领料申请/WX非生产退料申请；MF_CK→CK出库/KB出库退回
- ⚠️ **这些表里的 BIL_ID/BIL_NO = 转入单的ID/号**（转单来源），不是本单据ID——用它过滤单据类型会把数据全部滤错
- 单别→主表（主要一对一；ER/EP 共用 MF_EXP）：MO 制令单→MF_MO｜TW 托外加工→MF_TW｜TB 托工缴回→MF_TB｜TC 托工退回→MF_TC｜TD 托工折让→MF_TD｜JH 计划生产→MF_JH/TF_JH（§2）｜MM 成品缴库→MF_MM0｜SQ 请购→MF_SQ｜IC 库存调拨→MF_IC｜MC 原料调拨→MF_MC｜NL 挪料→MF_NL｜PI 盘点→MF_PT｜QV 初盘→MF_CP｜QC 报价→MF_QTS(触发器a2在此)｜MB BOM组合生产→MF_MB｜BX 报销→MF_BX｜ER/EP 其它收入/支出→MF_EXP｜CN 收款申请→TF_MONML(唯一TF_表头，特例)

### 2.2 数据字典关键点（官方字典已导出9张表：MF_MO/MF_MP/MF_POS/TF_MO/TF_MP0~3/TF_POS，格式=表名,序号,字段名,中文名,类型,长度,主键）
- TF_MO：QTY_RSV 应发量 / QTY 已领数量 / QTY_UNSH 未审核已领 / TW_ID 托外否 / ID_NO 配方号
- TF_MP1：MRP_NO 成品代号(最阶成品) / **ID_NO=母件货品->版本号(配方号)**（组件行才有，如 113X007006->01，识别父件用这个；**不是特性**） / LLC 低阶码 / PO_YES 采购或自制 / OS_ITM 受订单项次；**NUMBER 字典标"母编号"与实际不符**（值形如 0001_011）：**尾缀 '_001' 的行=父行**（事实清楚，可用于识别父行）；非 '_001' 的子行**顺序/取值不明**，不要用 NUMBER 给子行排序或取值
- TF_MP2：MRP_NOS 母件货品 / PO_ID 转单标志 / QTY_PO 已下单量 / QTY_AD 建议量
- TF_MP3：MO_NO 制令单号 / TW_ID 托外否 / BOM_NO 母配方 / QTY_MO 已下单量
- TF_POS：MRP_NOS 母件货品 / ID_NO 母件配方 / BIL_ID 转入单ID / OTH_NO 其它转入单 / QTY_RK 出入库累积 / QTY_PS 已交数量
- MF_POS：CUS_NO 客户/厂商(采购单里=供应商) / PO_SO_NO 原受订单号 / CLS_ID 结案标志

### 2.3 权限控制要点（SPC_PSWD.CTRL_ID 常用项，做报表/改数据前先过权限）
- 报表/自定义SQL：ChkUseDMLSQL(自定义报表是否允许UPDATE语句)、SQLEDIT、RptSelfDefSQL(报表自定义栏位SQL)、KCREPORTNOTCHK/UNKCREPORTNOTCHK(库存/非库存报表不受权限控制)
- 特性：PRDMARK_CHK 管制特征权限、**CboCboBill_Prdt 单据的货品特征必须输入**（系统开关：关闭时单据允许空特性）、BtnChk_Mark 特征模版货品必须输入特性
- 数据范围：FASECB_WH_SEL 可查询的仓库、FASEA1_SAL 分管责任业务、FASEA_CUST 客户厂商代号选择、FASECA_SAL_WH 仓管人员、FASECA_SAL_CG 采购人员、FASEA1_AREA_NO 分管区域、FASECA_IDX1 中类设置
- MRP 转单：MRPAB_POGenNo 采购建议转单 / MRPAB_MOGenNo 制令建议转单 / MRPAB_TWGenNo 托工建议转单
- 单据/审核：CHK_BIL_MO/SA/PC/BX 单据类别权限、ChkSHStocks 审核时检测库存、ISOVERSH_SO 受订单越级审核、ChkSpanMonth 跨月审核管制

<!-- patch:v1.9:sec2 -->

## 3. 单据状态口径（审核/作废通用；**结案字段按表不同**）
- 已审核=`isnull(ltrim(rtrim(chk_man)),'')<>''`；已作废=cancel_id非空；**结案标识按表不同、以实际为准**：MF_MO/MF_TW 用 close_id='T'；MF_POS/MF_PSS 用 CLS_ID（未结案=CLS_ID IS NULL）；MF_ARP 用 CLOSE_ID（'T' 已结案）；CLS_DATE=结案日期
- **审核后才影响库存/回写数量**

## 4. 特性体系 ★核心
### 4.1 结构
- PRDT.MOB_ID → PRD_MARK.MOB_ID；PRD_MARK.PRD_MARK=档案清单（分号分隔），**顺序决定各段位置**
- 品号 → 特征代号 → 档案清单（一次 join 出结果，别绕 MOB/PMARK）：`SELECT a.PRD_NO, a.NAME, a.MOB_ID AS 特征代号, b.PRD_MARK AS 档案清单FROM PRDT a LEFT JOIN PRD_MARK b ON b.MOB_ID = a.MOB_ID
    WHERE a.PRD_NO IN (...);`
- 清单含组合档案：S1S2(座背材质+颜色)、S3S4(扶手脚)、S6S7(横档)、S8G9(茶几)，用于**纯数字成品编码**（品号不含字母）的 MOB 档案组（a1/a5/a11/a6，最长12段=4个组合档案×3段：组合段+前段+后段）；含组合档案的 MOB 一般不挂在含字母编码的成品上（s3s4 模板的组合段 INSERT 也显式排除 prd_no LIKE '%A%/%B%/%S%/%X%'）。【旧版误写"沙发族 MOB"，已更正：组合档案 MOB 不挂在沙发编码上；**沙发是本厂产品**（310 沙发仓(沙发为本厂产品)仓）。本厂产品=礼堂椅/机场椅/实验椅/沙发，成品编码均为纯数字、不含字母】
- 档案定义表 PMARK：FLDNAME/DSC/SIZE；**所有档案 SIZE=2**（含组合档案）
### 4.2 值串解析规则（v1.2 修正）
- **每个档案固定占 2 位**（以 PMARK.SIZE 为准），按清单顺序拼接；组合档案也是**一个 2 位编码**，不是两个子值拼接
- 组合档案的字典描述用 `+` 连接两个子描述（如"材质规格+颜色"）；**子档案（S1/S2…）不单独占位**，取子档案值/描述须用 zzl_fn_parse_pmark_* 拆解（参数：父货品, 清单, 值串, 目标档案；**目标档案必须是清单里实际存在的档案名**——成品清单只有 S1S2 时传 'S1S2' 得该段值、传 'S1' 返回空；子件清单 S1;S2;W1;W2 可直接传 'S2'，§5）
- 空值=两个空格占位（SPACE(SIZE)），保证位置不偏移；生成时会裁剪末尾空段（--/----/------；如末段 C1 未选=空格会被裁掉，**中间空段不受影响**）→ **存储值串可能短于 段数×2**（逻辑定长、物理可短）
- ⚠️ 旧文档"组合档案占4位"的说法与当前系统不符，已废弃；解析历史数据错位时需甄别是否旧格式
### 4.3 字典与描述
- 三层：PMARK_DSC1(按货品) > PMARK_DSC2(按中类idx1) > PMARK_DSC(全局)。**读描述时三层一般不会同时命中**：加上货品/中类/值约束后同一特性只在一层登记、其余为空 → `fn_get_dsc` 的 TOP 1 与 `fn_find_pmark_dsc_t` 的字符串相加结果一致，"按优先级取"与"相加"两种读法等价。示例：`select dbo.fn_find_pmark_dsc_t('a1','021401020401 0203','036','11036001','S3S4;')` 与 `select dbo.fn_get_dsc('11036001','S3S4','01')` 都返回 `镁合金(标配)+新闪银粉PA-15(标配)+座背板2件包`（**列含义、控制列、实查结论详见 §4.7**）
- **键结构**：`FLDNAME`+`VALUE`(2位码)+`DSC`(描述)，**范围列互斥**——DSC1=`PRD_NO`（货品）、DSC2=`IDX1`（中类）、DSC(全局)无范围列。例：DSC2 的 `M1 / IDX1=13001 / VALUE=2L / DSC=科一270-38灰色西皮` → **一条被该中类下所有品号共用**，删改影响整个中类
- **PMARK_DSC3：空表、未启用**（SP_GetPrdMarkDSC @FLAG=3 分支保留但无数据），不用管
### 4.4 特性继承与默认规则（fn_find_pmark_value_S1S25_2，源码确认）
- 签名：(父货品, 父特性值串, 子货品)；按**子件** MOB 清单逐段生成
- 匹配继承：子件字典值与父件同名字段的实际值+描述匹配（描述比较忽略'(标配)'后缀）→ 取该值
- 未匹配时分两类：
  - **空格兜底字段**：S1,T7,T8,T9,W1,S4,S7,S8,G9,O1,O2,O3 → 补空格（源码清单字面量 O1:O2:O3 用冒号，子串匹配仍命中）
  - **其余字段** → 取该字段字典最小值 MIN(value)（货品/中类/全局三层合并）
- 收尾：空格↔'-'转换，末尾1~3个空段裁剪；全空返回''
- 多段货品默认值=**每段各取最小**（如三段=010101），不是整串'01'
### 4.5 特性异常类型
1. **空**：匹配失败且字段在空格兜底清单→空，沿 MP1→MP2→POS 传播；修数据修**源头表**
2. **值不匹配/错误继承**：子件段取了字典默认而非父件值（案例：T4=14左右脚不带扶手 vs 子件01左右扶手脚→实物做错，不报错，比空更危险）
3. **解析错位**：把组合档案按4位切→后续段全错位（现行规则：一律2位）
4. **手工改值 / 关闭自动更新**：造成表面不一致。⚠️ MF_TW_Z.u_mark='T'（托工单"不自动更新特性"）或 MF_MO_Z.mark_y='T'（制令单"不自动更新特性"）勾选后触发器不再维护特性，可能被人手改错。注："采购单特性空、托工单特性有值"是两条链计算函数不同时期的**历史现象**，现已统一用 S1S25_2、结果一致（§10.15）
5. **结案单据**：tw_a12 条件含 close_id='F'，结案后不再维护

### 4.6 特性值串的存放位置 ★易错
- **PRDT 没有 PRD_MARK 列**：存货档案只存 `MOB_ID`（特征代号，如 c31）→ 关联 `PRD_MARK` 得档案清单 `S3;S4`
- 特性值串（如 `01060303`）只出现在：库存表 **PRDT1**（wh+prd_mark+qty）、各单据表头/明细（`MF_TW.PRD_MARK`、`TF_TW.PRD_MARK`、`TF_POS.PRD_MARK`…）、MRP 暂存 TF_MP0
- 按业务选表：查库存→`PRDT1`；查某张托工单→`MF_TW`/`TF_TW`；查"这个品号挂哪些特征档案"→`PRDT`+`PRD_MARK`
### 4.7 特性字典三层详解（PMark_Dsc 族，字典+实查 2026-12-24）
**结构**：三层共用 `(FLDNAME, VALUE, DSC)`，靠**范围列**区分层级
| 表 | 范围列 | 唯一键 | 共用范围 | 判重复描述的键 |
|---|---|---|---|---|
| `PMark_Dsc` | **无** | `FLDNAME`+`VALUE` | **全系统所有货品** | `(FLDNAME, DSC)` |
| `PMark_Dsc2` | `IDX1` 中类代号 | `IDX1`+`FLDNAME`+`VALUE` | 整个中类 | `(IDX1, FLDNAME, DSC)` |
| `PMark_Dsc1` | `PRD_NO` 货品代号 | `PRD_NO`+`FLDNAME`+`VALUE` | 单个货品 | `(PRD_NO, FLDNAME, DSC)` |

**列含义（字典原文，非猜测）**：`FLDNAME`=分段英文名称(A20)、`VALUE`=值(A100，实际存2位码)、`DSC`=描述(A100)、`UP_DD`=上次更新时间(**类型 T=timestamp/rowversion，存二进制，不能当日期比较**)、`CHK_DFT`/`IS_DFT`=默认值(A1)、`REM`=摘要(A100)、`UP_BJ`=标准报价(N)、`UP_HJ`=内部核算价(N)、`DSC_CN`简体(100)/`DSC_TW`繁体(100)/`DSC_US`(200)/`DSC_VN`/`DSC_TH`/`DSC_JP`/`DSC_KR`(各200)——**三层齐全**
- **仅 Dsc1 有**：`DEF_ID`缺省值(A1)、`S_DD`启用日期、`E_DD`截止日期、`ASSDYE_AA`天心专用说明(A10)
- **仅全局有**：`STOP_YW`**停用业务类型**(A4)
- **Dsc2 最"素"**：只有 CHK_DFT/REM/IS_DFT/UP_BJ/UP_HJ，**无任何生效期或停用控制**；且 `DSC` 列字典注释**未汉化**（原文就叫"DSC"）→ 字典自身维护不全（§10.19）
- 后果：判"某特性今天能不能选"必须**先定层**——Dsc1 有日期窗、全局有业务类型停用、Dsc2 完全不管

**优先级与陷阱**：`DSC1 > DSC2 > DSC`，但 `fn_get_dsc`/`zzl_fn_find_value_by_dsc` 是三层 UNION ALL + `TOP 1` **无 ORDER BY**（§10.7）→ 同值多层登记时命中不确定；**全局层无范围列、唯一键只有 FLDNAME+VALUE，一旦重复影响全部货品**，比 Dsc1/Dsc2 危险得多

**全局层没有维护模板**：§12 的特性添加模板只 INSERT `PMARK_DSC1`（组合段/前段/后段），**全局层只能人工维护** → 空描述、漏描述容易积累（下面即实例）

**实查现状（2026-12-24 全库）**
- 全局层**无真重复**（按 `(FLDNAME,DSC)` 分组无 cnt>1）
- 唯一异常：**M3(面料颜色) 下 29 个空描述编码**：6J,9E,9F,9H,9I,9P,9Q,9S,9T,9Z,A1~A9,C6,D1,E1,G3,H5,L3,M3,M4,P5,Q5。值形如 00~ZZ 顺序 → 疑为 `ZZL_fnGET_MARK_VALUE` 类批量生成后未填描述（**推断，未证实**）
- 影响面：841 个品号的清单都挂 M3，但**仅 6 个码有库存**——`9H(1) A8(2) H5(2) M3(3) M4(2) Q5(4)` 共 **14 件**；Dsc1/Dsc2 覆盖**全为 0**
- 危害机制：`GetPrdtMarkDSC` 对匹配不到描述的段**直接跳过**（§10.35）→ 这 6 个码的单据/报表**特性描述缺一段**，且不报错
- **处置状态：全部未执行**（2026-12-24 明确"先不删"）。待办：
  1. **6 个在用码补 `DSC`**——颜色名须业务/仓库按实物确认，**禁止自编**（编错比空着更危险）；补时同步 `DSC_CN`（中文报表走简体列）
  2. **23 个未用码可删**（无库存、无上层覆盖、无引用），脚本备好未跑，见 §12

## 5. 已知存储过程与函数清单 ★（v1.2 新增；标"源码确认"者为已读源码，本包不放源码）
| 对象 | 类型 | 参数 | 用途 | 实现要点与坑 |
|---|---|---|---|---|
| fn_find_pmark_value_S1S25_2 | FN | (父货品,父值串,子货品) | 子件特性继承（采购/托工共用，tw_a12 在用） | 规则见 §4.4 |
| fn_find_pmark_value_DEFAULT | FN | (货品) | 全默认特性=各段字典最小值拼接 | 三层字典会产生多行、靠 substring(段数×2) 截断，**结果可能不稳定，用前抽验** |
| fn_find_pmark_dsc_t | FN | (mob_id,值串,idx1,货品,控制串) | 值串→描述（报表规格/描述列） | 按 PMARK.SIZE 逐段切；三层描述**字符串直接相加**（同值多层登记→文字重复）；段名须出现在控制串(如'T1;S1;')才输出，组合档案需控制串含'S1S2;' |
| fn_get_dsc | FN | (货品,fldname,value) | 单段值→描述 | 源码确认：三层 UNION ALL → JOIN PRDT(货品/中类/全局均可命中) → TOP 1 **无 ORDER BY** → 不保证层级优先级，同值多层登记结果不确定；值比较前 trim |
| ufn_GetMatchedE1Value | FN | (主件货品,主件特性,子件货品,主件mob_id,子件目标分段) | 按分段返回子件特性值（2026-01 新增） | 规则A同分段同描述＞B跨分段描述匹配(忽略'(标配)')＞C跨分段首字母+描述(提示"特性分段错误")；内置 debug_info 可看中间步骤，排查"值错误继承"比黑盒函数直观 |
| fnget_mark_value_prd_no | FN | (货品, fldname) | 返回该货品该特性档案**下一个可用特征值**（2位码） | 特性添加模板用它给新描述分配 value（MX1）；用法见 §12 特性添加模板 |
| SP_GetPrdMarkDSC | SP | @FLAG, @FLDNAME, @VALUE, @PRD_NO, @DSC输出 | 分层取描述 | 1=DSC1按货品；2=DSC2按中类；3=DSC3(空表未用)；9/10=取PRD_MARK.REM档案名(10带END_DD有效期)；else=全局DSC |
| zzl_fn_parse_pmark_value | FN | (父货品,清单,值串,目标档案) | 按档案名取2位值 | **目标档案须是清单中实际存在的档案名**：清单只有组合档案 S1S2 时，`select dbo.zzl_fn_parse_pmark_value('11036001','T1;S1S2;S3S4;T4;T5;S6S7;T7;T8;S8G9;W1;W2;C1','021401020401 0203','S1S2')`→'14'，传 'S1' 则返回空；子件清单为独立档案时 `select dbo.zzl_fn_parse_pmark_value('111A001001','S1;S2;W1;W2','021401','S2')`→'14' 正常（§4.2） |
| zzl_fn_parse_pmark_dsc | FN | 同上 | 按档案名取描述 | 组合档案返回完整'+'描述；子档案按左右位置拆'+'（无'+'时左位=整段、右位=空）；值或描述空→返回空 |
| zzl_fn_find_value_by_dsc | FN | (fldname,dsc) | 描述→编码 反查 | 三层UNION TOP 1 **无排序**，重名描述有风险 |
| ZZL_fnGET_MARK_VALUE | FN | (fldname) | 生成下一个未占用2位编码(00~ZZ) | 基于全局PMARK_DSC；用sys.objects生成序列 |
| zzl_fnGetNextFeatureValue | FN | (fldname) | 同上（**重复实现**） | 仅查全局层；建议与上条二选一 |
| fn_find_pmark_value / S1S2 / S1S21_DEL / S1S23_DEL / S1S24 / S1S25_1 / S1S26 | FN | — | 历史版本家族 | _DEL=弃用；现行以 S1S25_2 为准 |
| dbo.GetPrdtMarkDSC | FN（标量，逐行） | (@prd_no varchar(255), @prd_mark varchar(255)) → nvarchar(1024) | 特性值串→特性描述，形如 `/红/XL`（段间"/"分隔、首字符即"/"） | ★源码已读(DB_003, 2026-12-24)：PRDT.MOB_ID（特征代号，如 a1/c31）→ PRD_MARK 表按 mob_id 取";"分隔档案清单（如 a1→'T1;S1S2;S3S4;T4;T5;S6S7;T7;T8;S8G9;W1;W2;C1'）→ 逐段按 PMARK.SIZE **逻辑定长（每段 2 位）**截取 @prd_mark → 在 PMARK_DSC ∪ PMARK_DSC1 ∪ PMARK_DSC2 按 fldname+value+prd_no+idx1 查描述拼接；**MOB_ID 与 PRDT.IDX1 都要查**：IDX1=中类代号，PMARK_DSC2（按中类）靠它匹配；依赖 dbo.GetSplitOfIndex；@prd_mark 为 NULL/空时循环不执行、返回 ''（安全）；详见 §10.33~36 |

### 5.1 系统级对象（非业务，写脚本需知）
- **锁表族**：BIL_LOCK/BIL_LOCK1/BIL_LOCK_LG、LOCK_TBL/LOCK_TBL1/LOCK_DL、PRDT1_LOCK、wh_lock、TF_LOCK、TF_CLOCK/MF_CLOCK/YG_CLOCK、MAIL_BLOCK、TB_POS_TBLOCK；配套 SP_ReadLock_ID/SP_ReadTF_LOCK/SP_WriteBil_Lock1/SP_WritePrdt1_Lock/SP_LOCK_ESCALATION → **直接 UPDATE prdt1/tf_pos 等可能绕过程序锁，批量改数前评估**
- **BOM 展开族**：SP_LOCATEBOM_NO 及 _OL/_GRPD/_SO/_BOM/_GRPD_BOM/_GRPD_SO（查 BOM 用现成 SP，别手写递归）
- 其他：sp_browser_paging_nolock（分页）、ufnGetLocalDate/_Sun（本地日期）
- **日志/审计表**：TRIGGER_LOG（mo_a12 每次触发写 START/END，含操作人，可用于排查"特性何时被算过"）；tf_bom_wh103_audit（BOM 仓改 103 审计）

<!-- patch:v1.9:sec5 -->

## 6. 触发器地图（2026-12 全库实查：21 个，启用 12 个）
- **TF_MP1**：A1_12（启用，AFTER INSERT/UPDATE/DELETE）——只给 **prd_mark 为空** 的行补值、不覆盖：
  ① 普通需求行：子行 a(mrp_no 非空) 经 mp_no+os_itm+so_no 找父行 b，要求 **b.mrp_no 为空** 且子货品 USE_PRDMARK='T' → S1S25_2(b.prd_no,b.prd_mark,a.prd_no)。⚠️ 多阶展开时父行自己也有 mrp_no → 不成立 → 子行留空（待验证）
  ② SO_NO 含 'JH' 的行（来源=计划生产单 JH，§2）：从 TF_JH 取父货品特性；NUMBER 尾缀 '_001' 为父行、其余为子行（子行顺序不明，勿用 NUMBER 排序）
  ③ DELETE 无处理逻辑；A1（旧版，已禁用）
- **TF_TW**：tw_a12（启用）：S1S25_2(MF_TW.MRP_NO, MF_TW.PRD_MARK, TF_TW.PRD_NO)；条件 u_mark='F'或空 且 close_id='F'
- **TF_MO**：mo_a12（启用）——制令单料行特性当场计算（不是复制MP1）：
  ① 生效门槛：**INSERTED 恰好 1 行**（@i_have=1）且 mf_mo_z.mark_y<>'T'；TRIGGER_NESTLEVEL>1 退出；多行批量操作**整体跳过→特性留空**
  ② 父特性来源：MF_MO.BIL_NO=TF_RM.RM_NO → TF_RM.BIL_NO=TF_MP1.MP_NO(EST_ITM关联) → TF_MP1 中 NUMBER LIKE '%_001' 的父行(DPRD_NO/PPRD_MARK，含义待查 DICT_FLD)
  ③ 计算：S1S25_2(父货品,父特性,本行货品)；**结果为空 → fn_find_pmark_value_DEFAULT 兜底**（★MRP 链 A1_12 无此兜底 → 两链不一致的根源）
  ④ 每次触发写 TRIGGER_LOG 两行(START/END)，可查 `select * from TRIGGER_LOG order by 1 desc`
  ⑤ mo_a1/mo_a1_1（旧版，已禁用，不必了解）
- **TF_BOM**：trg_tf_bom_wh103（启用）——**纯审计不改数据**：prd_no LIKE '%B%'（含字母 B 的部件编码；成品为纯数字）且仓库被改为 '103'(扶手脚成品仓) 时，记录 old/new 仓、登录名/主机/IP/原始SQL 到 tf_bom_wh103_audit（说明有人追查过 BOM 默认发料仓=103 的问题；审计失败不回滚）
- **TF_QTS**：a2（启用）——prd_no LIKE '%PU%' 的行自动编号：取该货品 MAX(prd_mark)+1 补零2位。⚠️疑点：多行插入时 @prd_no 取值不定；UPDATE 覆盖该货品**全部行**而非仅插入行
- **MF_POS_Z**：MF_POS_CU_NO3（启用）；**MF_PSS**：trg_UpdateQrbz2（启用）/trg_UpdateQrbz（旧版，已禁用）；**TF_PSS**：trg_UpdateQrbz1（旧版，已禁用）
- **CUST**：SaveCust、TR_CUST_DEL_SYNC_SPC_PSWD（启用）；SaveCust22_禁用
- **PRDT_PIC / SALM / SH_DJ**：TR_*_Pic_Mobile（启用，移动端图片）
- 禁用（旧版触发器，已停用，不必了解内容）：MF_MM0.mm1、TF_MM0.mm0、MF_MP.MP_A1_13
- **TF_MP2/TF_MP3/TF_POS/MF_POS/PRDT1/MY_WH 上无触发器**；改表前先查 sys.triggers

## 7. MRP→采购/托工 链路
生产需求分析(库存不足) →[A1_12]→ TF_MP1 → 采购建议转单 → TF_MP2 → 采购单(TF_POS, os_id='PO')
自制/托工建议 → TF_MP3 → 托工单 TW →[tw_a12]→ 明细特性
（TF_POS 中采购/订单号都在 OS_NO 列；采购与托工特性逻辑一致，同用 S1S25_2）

## 8. 已定业务口径（订单仓库存异常报表）
- 订单仓清单 ('101','102','103','104')；**'' 已定案删除**：TF_MO.WH='' 仅 5 行/65,372，全是 2022 年材料 3020303097 的历史漏填，MY_WH 无空仓；⚠️ PRDT1 中仍有 WH=''或 NULL 且库存≠0 的脏数据，做库存口径时单独排除/处理
- 子仓 101.01 外贸当前无库存；105(820)/106(3,454)/106.01(5,154.74)/108(15,866.5) 有库存但非订单仓，不纳入
- 缴库=已审核+未作废 TF_MM0，按实际入仓仓归集；领用=TF_MO.qty **仅发料仓∈订单仓**（非订单仓领料占84.4%，计入即假差异）
- 受订=TF_POS(os_id='SO')已审核未作废；差异=缴库−库存−受订已出−成套领用
- 负库存（prdt1.qty<0）约 −26,118：8 委外仓 38 行/−14,109、204 10 行/−11,931、8.06/30802/105/30203 零星；**订单仓无负库存**；报表用 qty<>0
- 仓库角色（MY_WH 实查；旧说法"203/204/205原材料、108线边、30301/30302委外"**作废**）：
  · **订单仓=101座背板/102横档/103扶手脚/104茶几板成品仓**，均 UP_WH='1'；与特性组合档案一一对应（S1S2座背/S6S7横档/S3S4扶手脚/S8G9茶几）→ 订单仓本质=**按产品族划分的成品仓**
  · 1 族：105 PMC样品(105.1停用/105.2研发样品)、106 外购成品(106.01虚拟仓，虚拟仓有库存属正常)、**108 成品可用库存仓**、107 模具仓位（UP_WH='0000'，按业务角色归此族）
  · 2 半成品仓族：201/202/203/204(名称停用)/205/206(停用)/**207 部件半成品仓5**/208 A3白胚/209~211 包装车间(停用)/288 委外不足临时/289 日常用品
  · 3 原材料仓族：301 五金原材料(30101卷材/30102管材/30103板材/30105·30106纸箱/30107车间现场)、302 辅料、303 配件(30301标准件/30302塑料件)、304~307 包材、308 PU车间(原材料仓族；与 8.20 并存，是否同一物理位置待确认)、309 礼堂椅物料、310 沙发
  · 8 委外加工仓族：8.01~8.32 **按供应商分子仓**（8.05盛屹/8.06永成喷涂/8.14直爽五金/8.20 PU车间(委外仓族)/8.24锐迪…）；TF_MO 出现 8.xx = 发给委外供应商，正常
  · 其他：0000 期初、4 外协、5 待处理、6 不良品、7 报废、109~112 展厅/礼堂椅
- **生产日报口径（2026-12-28 实查）**：界面"生产量"=`TF_WR.QTY_FIN`；界面"不合格量"=`TF_WR.QTY_LOST`，**已包含报废 + 返工**；`QTY_PASS`/`QTY_NOTPASS`（制程合格/不合格量）是另一组字段，**≠ 界面"不合格量"**，不要混用。**报废数量** = Σ TZERR.QTY，条件 `TZERR.PRC_ID IN ('1','2')`（强制入库/报废入库）且 `MY_WH.INVALID='T'`（按 `TZERR.WH2` 关联仓库）；**返工数量 = 不合格量 − 报废数量**（出现负数=日报未填不合格量或异常单仓库旗标有误，先逐单对账，别用 CASE 压成 0）。一张通知单可有多行日报、一张异常单只对应一行日报 → 明细用 `OUTER APPLY` 按 `TR_NO` 汇总，汇总表先按 `TR_NO` 去重合计再 JOIN <!-- patch:v2.2:sec8 -->

## 9. 报表 SQL 规范
- 参数 `:参数名!描述` 格式；留空=不过滤；模糊 like '%'+@x+'%'
- 临时表 #d/#t/#s 三层；**开头+结尾双清理**（同会话不自动销毁）
- FOR XML PATH+STUFF 拼清单；中文列别名

<!-- patch:v1.9:sec9.1 -->
### 9.1 中文列名规范 ★（2026-12 销货单全字段报表实锤）
- **格式固定 `[中文名-表名.字段英文名]`**，如 `[单号-MF_PSS.PS_NO]`、`[项次-TF_PSS.ITM]`。别名内表名两侧**不加方括号**（内层 `]` 会提前闭合别名→语法错，§10.24）。多表同名列（MF_PSS/TF_PSS 都有 PS_NO/PS_ID/PRD_NO/OS_NO…）全靠 `-表名.` 后缀区分。
- 中文名来源 `SunSystem..DICT_FLD.NOTE`，匹配条件必须写 `f.FLD_NAME=c.name AND (f.TAB_NAME=t.name OR f.TAB_NAME=t.name+'.DB')`（§2：表名带 .DB 后缀）。NOTE 为空→回退 `[英文字段-表名.英文字段]`（实查 MF_PSS 无中文字段：QTY_INV/QTY_CASH/AMTN_INV/AMTN_CASH/SCUS_NO/SOUTYPE/SGTFLAG/POS_NO…）。
- 函数/计算列按主来源字段命名：`dbo.GetPrdtMarkDSC(b.PRD_NO,b.PRD_MARK) AS [特性描述-TF_PSS.PRD_MARK]`（**不要 CAST 成 varchar**，见 §10.35）；无单一来源的合成列直接用中文描述（`[库存说明]`、`[参与合计的单号及数量]`）。
- `*` 不能起别名 → 全字段报表必须**逐列枚举**：`sys.columns`+`sys.tables` 生成别名清单，动态 SQL 拼好后 `SELECT @sql` 另存为**静态版**；之后改报表只动"开头手写列"与"结尾 FROM/WHERE"两处，中间列清单不碰（生成器见 §12）。
- 动态 SQL 规矩：中文字面量一律 `N'...'`；**生成的 SQL 内不写 `--` 注释**（§10.27）；别名手工拼 `'['+…+']'`，**不要用 QUOTENAME 拼别名**（输入 >128 字符返回 NULL 且不报错→整段 @cols 变 NULL）；超长中文名先 `LEFT(…,100)`。
- **同一张表用两次**（母件/子件各 JOIN 一次 PRDT、母件仓/发料仓各 JOIN 一次 MY_WH）：第二个别名在字段名后加 `_1`——`[名称-PRDT.NAME_1]`、`[仓库名称-MY_WH.NAME_1]`；不加则结果集重名、Excel 导出会被改名。档案表 NOTE 过于泛化（MY_WH.NAME=名称）时中文用带语义的"仓库名称"；**NOTE 含连续空格**（PRDT.KND 实查='大   类'）先压缩空白再拼别名。（暂定规则，2026-12-29 白胚 BOM 导出采用）
- **自定义扩展表 `_Z` 不在字典**：中文取 `FACE_FLD.REM_GB`，格式不变，如 `[产品描述-MF_BOM_Z.PRD_DSC_BM]`；函数列统一命名 `[特性描述-表.PRD_MARK]`，表头/表身各一列，靠 `-MF_BOM.`/`-TF_BOM.` 区分；BOM 版本列从 BOM_NO 拆出，挂 `[版本-MF_BOM.BOM_NO]`（§10.38）

## 10. 已知坑清单
1. sum(qty-qty_rtn) 任一侧 NULL→整体 NULL→被兜成0，**每项单独 isnull**
2. 同会话重跑→临时表已存在报错→开头结尾双清理
3. TF_MO.WH='' 共 5 行/65,372，全是 2022 年材料 3020303097 的漏填历史数据（含 1 行特性 01060303；MO26110015 日期 2022-06-11 与单号年份不符）→ 订单仓清单删掉 ''
4.（**撤销旧结论**）'8.05'/'8.24'/'8.20'/'8.14'/'8.06'/'106.01'/'0000'/'1'/'7'/'105.2' 全部是真实仓库；层级码带小数点是正常设计。判仓库合法性必须 join MY_WH，**不可用 like '%.%' 当脏数据**
3b. 204 名称含"（停用）"但 STOP_DD 为空，仍有 2,286 行发料和 −11,931 负库存；303 STOP_DD=2024-08-09 仍有 72 行发料 → STOP_DD 不拦截
3c. 层级疑点：107 UP_WH='0000'（v2.1 更正，原误写 '4'）、310 UP_WH='309'、30301/30302 UP_WH='3' 而非 '303'；MY_WH 混有库位码（2BQ-1~4/2L-1~6/2K27-40）
4. 特性空值沿单据链传播，修源头表（MP1）而非末端
5. 触发器含 close_id='F' → 结案后不再维护
6. 测函数返回用 isnull(...,'&lt;NULL&gt;') 显形，并说明在哪个库执行
7. fn_get_dsc（源码确认）/ zzl_fn_find_value_by_dsc：TOP 1 无 ORDER BY，跨层重值/重名不确定
8. **组合档案按2位解析**（旧文档4位说法已废弃）；存储值串可能因末尾裁剪短于段数×2
9. fn_find_pmark_dsc_t 三层描述**相加**：同值在多层登记才会重复输出（实际同值一般只在一层登记，§4.3）；组合档案须控制串含组合名
10. fn_find_pmark_value_DEFAULT 多层多行+截断，默认值可能不稳定
11. like '%B%'/'%C%'/'%A%'/'%S%'/'%X%' 是在**排除含字母编码的部件/半成品**——本厂成品编码为纯数字、不含字母（§4.1），**不会误伤成品**；反过来也不能用字母匹配找成品，成品判别用 `PRD_NO NOT LIKE '%[A-Z]%'`
12. **A1_12 只在"父行 mrp_no 为空"时才算子行特性，且只填空不覆盖** → 多阶 MRP 的子行天然可能留空并沿 MP1→MP2→POS 传播（待验证规模）；TF_MP2/MP3 无触发器兜底
13. 业务表有锁表族（§5.1），批量 UPDATE prdt1/tf_pos 等前评估程序锁
14. **mo_a12 只在 INSERTED=1 行时生效** → 批量过账/批量改制的制令单料行特性不会被维护；订单仓报表"领用"列关联 #t2 时注意 prd_mark 可能为空
15. **两条链兜底不一致**：制令单链(mo_a12)算不出→DEFAULT兜底；MRP链(A1_12)算不出→留空并沿 MP1→MP2→POS 传播。这是旧版"采购单特性空、托工单特性有值"现象的历史解释；**该现象现已不存在**（两条链现用同一特性计算函数 S1S25_2，结果一致）。仍需注意 MF_TW_Z.u_mark / MF_MO_Z.mark_y='T' 时触发器不更新特性、可能被人手改错（§4.5）
16. **一表多单据**（§2.1）：MF_IJ 8种、MF_ML 6种、MF_PSS 6种(含SD销货折让)共用一表；且各表单据ID字段名不同（OS_ID/PS_ID/MLID/IJ_ID；**OS_ID 同名不同义**：MF_POS=单据类别，MF_PSS=原单类别），**BIL_ID/BIL_NO=转入单**而非本单ID——统计不带单据ID过滤或用错字段=把进货和销货、领料和退料混算
17. 现存量=PRDT1(已审核)+SH_PRDT1(未审核)；现存量查询硬编码仓库清单含 WH='' 和名为'IsNull'的字符串仓库；**'IsNull' 不是真实仓库**（§10.3b 列出的仓库全部真实），它指 PRDT1 中 WH 为空/NULL 的脏数据行——其中确有库存≠0 的异常行；做库存口径先决定是否排除
18. SPC_PSWD.spc_id 是逗号串：匹配用 CHARINDEX(','+值+',', ','+spc_id+',')；按业务员/仓库出报表必须先过 FASEA1_SAL / FASECB_WH_SEL 权限
19. **数据字典标注未必等于实际使用**：TF_MP1.NUMBER 标"母编号"与实际不符：仅尾缀 '_001' 可用于识别父行，子行顺序不明；母件信息在 ID_NO（TF_MP1.ID_NO=母件货品->版本号/配方号，§2.2）；字段含义以现场数据为准，字典（SunSystem..DICT_FLD）只作参考
20. 单据特性为空不一定是计算失败：系统开关 CboCboBill_Prdt（单据的货品特征必须输入）关闭时允许空特性保存；排查特性空值先确认此开关状态
21. **Prdt1 中存在大量 qty=0 的行**：判断"某特性组合有没有库存"必须看数量（`HAVING SUM(qty)<>0` 或 `ISNULL(qty,0)<>0`），**不能用行是否存在（prd_mark IS NOT NULL）判断**；需要按窗口合计过滤时须再包一层 SELECT
22. **新增特性必须三处同步**：组合档案(S1S2/S3S4/S6S7/S8G9)+前段(S1/S3/S6/S8)+后段(S2/S4/S7/G9)各插一行 PMARK_DSC1（**§12 模板代码只覆盖 DSC1**；PMARK_DSC2/PMARK_DSC 的新增/删除脚本未提供，如需按中类/全局登记要另写），描述分别为 新材质+新颜色 / 新材质 / 原材质+新颜色；只插组合段会出现"组合描述能选、单段描述缺失"。T1/T4 等单档案只插一行。模板见 §12

<!-- patch:v1.9:sec10 -->
23. **字典 TAB_NAME 带 .DB 后缀**（§2 已载，仍踩）：生成器写 `f.TAB_NAME=t.name` 永不命中→中文名**静默回退全英文，不报错**。必须兼容 `t.name+'.DB'`。
24. **字典 NOTE 含 `[√]` 等方括号 → 别名被 `]` 截断**（★实锤）：MF_PSS.TAX_ID=`扣税类别(1不计税[√] 2应税内含 3应税外加)`、MF_PSS.ZHANG_ID=`立帐方式(1单张立帐[√] 2不立帐 3收到发票才立帐)`。`[√]` 是天心字典标"默认项"的惯用写法，**任何表都可能有**。`AS [扣税类别(1不计税[√] 2应税…]` 在第一个 `]` 闭合，剩余裸露→`消息102 "'2'的附近有语法错误"`。一次只报第一个错，修完 TAX_ID 必轮到 ZHANG_ID → **生成时统一清洗**：`[`→`【`、`]`→`】`、去 CR/LF。普通括号 `( )`、`+`、`/` 在 `[]` 别名里合法。
25. **多层 REPLACE 嵌套要数括号**（套中文名清洗时曾 5 个左括号只配 4 个右括号，即 §9.1 同一类现象）→`消息156 "关键字'FROM'/'AS'附近有语法错误"`（外层脚本，什么都没执行）。改用 CROSS APPLY 逐步清洗（x1 取默认→x2 换`[`→x3 换`]`→x 去换行），每行自配平。
26. **动态 SQL 的"第N行"≠编辑器第N行**：生成文本第1行=手写列，第N行=第N−1个字段。**分流口诀**：消息里有"(1 行受影响)"→外层已跑通、错在动态SQL；没有→外层脚本本身语法错。粘贴后先 Ctrl+F5 分析。
27. **生成的 SQL 禁用 `--` 注释**：复制丢换行变一行后，`--` 把同行后面的 `LEFT JOIN…`/`WHERE…` 全吃掉→`消息4104 无法绑定"c.NAME"`。要注释用 `/* */`。
28. `CAST(x AS varchar)` 不写长度=**截断30字符**；`YEAR(ps_dd)='2026'` 套函数不走索引→`ps_dd>='2026-01-01' AND ps_dd<'2027-01-01'`。
29. **MF_PSS 多单别共用**（实查 PS_ID：PB/PC/PD/SA/SB/SD，§2）→明细 join 只按 PS_NO 会串单别：必须 `b.PS_NO=a.PS_NO AND b.PS_ID=a.PS_ID`。SA=**销货单**（勿再称"进货单"）。
30. DICT_FLD 同一 (TAB_NAME,FLD_NAME) 可能多行→取中文用 `OUTER APPLY (SELECT TOP (1) …)`，否则列清单翻倍。
31. 结果集允许重名列（手写首列与生成列重复）不报错但易混淆→生成时 `AND NOT (t.name='MF_PSS' AND c.name='CLS_ID')` 排除。
32. **PRDT1 关联口径**：按 `prd_no+prd_mark+wh` 三键取 qty；同键多行直接 join 会让明细翻倍→先 `SUM(qty) GROUP BY` 成子查询再 join；`prd_mark` 为 NULL 时 `=` 永不成立→`ISNULL(…,'')=ISNULL(…,'')`。
33. **特性值 PRD_MARK 是逻辑定长拼接串**（源码实锤，§5）：每段宽度=PMARK.SIZE=2（按 fldname），段顺序=PRD_MARK 档案清单（按 PRDT.MOB_ID）；**物理上末尾空段会被裁剪**（串可能短于段数×2，中间空段不受影响，§4.2）。**手工解析必须按定长切，不能按分隔符切**；`''` 与 NULL 都表示"无特性"。
34. **GetPrdtMarkDSC 是标量 UDF，逐行×逐段查 PMARK_DSC 三表 union，循环内还重复查 PRDT.IDX1**（MOB_ID 取档案清单、IDX1 取中类，两者都要；是性能问题不是逻辑错误）→ 大结果集很慢。行数多时先按 `(prd_no,prd_mark)` 去重预计算成临时表再 join 回主查询。
35. **返回值 nvarchar(1024)、首字符即 `/`**：匹配不到描述的段直接跳过（少一个 `/`）；多行匹配时取值不确定（SELECT 赋值无 ORDER BY）。**CAST 成 varchar(200) 有截断+中文变'?'风险**（英文排序规则库），要么不转，要么 `CAST(… AS nvarchar(200))`。

36. **MOB_ID 在本库不是"审核模版"**：天心通用/接口文档里 `MOB_ID` 一律译为"审核模版"，但 DB_003 的 `PRDT.MOB_ID` 是**特征代号**（c31），指向 `PRD_MARK.MOB_ID`（§4.1）。同理 `TPL_NO`/`CHK_PRD_MARK` 是别家版本字段，本库**没有**——凭接口文档猜字段名会直接报 207。**外部文档只能补字典未载项，不得推翻 §2/§4 已确认的现场结论**
37. **"纠正用户"前先自查**：用肯定语气否定用户说法前，先确认 §2/§4 没有相反记载；本例即把 §4.1 的已知事实当成错误纠正，一次对话废掉三轮。结论必须能指回某个 §（对齐 §11 提问模板）
38. **PRDT 无 PRD_MARK 列**：对 `PRDT` 写 `PRD_MARK` 直接报 207（列名无效）。特性值串在 `PRDT1` 与单据表；`PRDT` 上只有 `MOB_ID`。**同名不同义**：`PRD_MARK` 表的 `PRD_MARK` 列=档案名清单（S3;S4），单据/库存表的 `PRD_MARK` 列=特性值串（01060303）——两个都叫 prd_mark，查错表必错。**同名不同义还有 ID_NO**：TF_MO.ID_NO=配方号、TF_MP1.ID_NO=母件货品->版本号、TF_POS.ID_NO=母件配方；**OS_ID**：MF_POS=单据类别、MF_PSS=原单类别
39. **CTE 只在单条语句内有效**（与临时表不同）：多步脚本（预览→#del→#pos→DELETE）跨语句引用 CTE 会报 `208 对象名 'xx' 无效`。凡后面还要用的中间结果一律 `SELECT … INTO #临时表` 落地，并在脚本开头统一双清理。附：`SUM(列)` 遇 NULL 会报「警告: 聚合或其他 SET 操作消除了 Null 值」，且全 NULL 组 `SUM` 得 NULL 而非 0 → `HAVING SUM(x)<>0` 要写 `SUM(ISNULL(x,0))`
40. **LEFT JOIN 后在 WHERE 里过滤右表列**（如 `b.BIL_NO LIKE '%SA%'`）→ 退化为 INNER JOIN，恰好把“缺”的行全滤掉；找缺口用 `NOT EXISTS`，或把右表条件移到 ON <!-- patch:v2.3:sec10 -->
41. **聚合函数里不能套子查询**（消息 130“不能对包含聚合或子查询的表达式执行聚合函数”）：`SUM(CASE WHEN EXISTS(…) THEN 1 ELSE 0 END)` 非法 → 先 `LEFT JOIN (SELECT DISTINCT …)` 派生表，再 `SUM(CASE WHEN x.列 IS NULL …)`
42. **一致率要排除“0=0 假一致”**：TAX 一致 4849/4857 是因为多数单税额本来就是 0；验证金额口径须限定 `税额>0.009` 子集，外币/人民币分开算
43. **“缺数据”先核实关联键再下结论**：曾臆测 MF_ARP.BIL_ID='AR'（实为来源单别 SA/SB…）→ 误报“2022~2026 全部缺应收”；“合并结帐”假设也被 ARP_NO 反查（TOP 30）推翻。排查缺口按**回写栏位分组**：两边都无 / 单头有号表无 / 表有单头无号 / 号不一致——只有“单头有号表无”是真丢失；“两边都无”再按 ZHANG_ID×审核×金额拆，未审核、立帐=2/3、零金额的都是正常缺
44. **同义列名各表不同**：税额 TF_PSS.TAX（非 TAX_MNY）；制单人 MF_PSS.USR / MF_ARP.USR_NO；审核人 MF_PSS.CHK_MAN / MF_ARP.CHECK_MAN → 写 SQL 前先 `sys.columns` 查一遍，不凭惯例猜
45. **TF_PSS.AMT 是含税金额**（应税内含）：未税=AMT−TAX，别再加税；AMTN 为空。人民币单 AMT(原币)=0、外币单本位币列=原币×EXC_RTO；SB 应收取负
46. **`SELECT *` 贴出的结果列序对不上表头**（MF_ARP 40+ 列）→ 验证口径一律显式列名；REM 等 text 列写英文标记（中文在英文排序规则库可能变 '?'）；子表无行时 CROSS APPLY 聚合为 NULL，要 ISNULL 兜底
47. **手工补录单据的固定动作**：①`sys.key_constraints` 查主键（MF_ARP=(ARP_ID,OPN_ID,ARP_NO)）②`sys.triggers` 看连带（MF_ARP 无）③`SELECT * INTO xx_BAK_日期` 留基线 ④候选落 #临时表、先核对锚点数字 ⑤`BEGIN TRAN`→INSERT→行数/金额/逐行三道核对→手动 COMMIT ⑥REM 写 'MANUAL … 日期' 便于精确回滚 ⑦补后“仍缺数=0”+ERP 界面抽查
48. **新增触发器/函数统一加 ZZL 前缀**（如 zzl_fn_*、ZZLPM*），与系统原生对象区分；旧脚本临时表名（#t2/#del/#ZZLPM2…）不统一，读旧脚本按注释理解，不再回头改
49. **扩展字段表 _Z 的 cu_so_no=生产任务单号**（第三方系统单号，≠mo_no，所有 _Z 表同口径）；特性异常先查 MF_TW_Z.u_mark / MF_MO_Z.mark_y 是否为 'T'（勾选=触发器不自动更新）
50. **不取字段的关联表要注释掉、不要删除**：`--left join TF_TZ E on A.TZ_NO = E.TZ_NO --生产通知单子表` 保留在 SQL 里，后人才能看出表间关系；需要其字段时用 `OUTER APPLY (SELECT TOP 1 … )` 取一行，避免明细翻倍 <!-- patch:v2.2:sec10 -->
51. **LEFT JOIN 明细表即使不取字段也会翻倍**：一张通知单对应多行 TF_TZ/TZERR 时，每行日报明细被复制多份 → 合计虚增；要么注释掉，要么先按关联键 `GROUP BY` 成派生表再 JOIN
52. **日报"不合格量"≠报废量**：`TF_WR.QTY_LOST` 含报废+返工，统计报废必须走 `TZERR.PRC_ID IN ('1','2')` + `MY_WH.INVALID='T'`，返工 = 不合格 − 报废；`QTY_NOTPASS`（制程不合格量）是另一字段，不要拿它当"不合格量"
53. **TZERR 的仓库列是 WH2（入库仓库），不是 WH**；仓库主档在本库叫 MY_WH（官方文档写 MF_WH）；报废仓旗标 = `MY_WH.INVALID='T'`
37. **BOM 表无 MRP_NO 列**：MF_BOM/TF_BOM 的母件、子件代号列都是 PRD_NO（字典：MF_BOM.PRD_NO=母件代号、NAME=母件名称、PF_NO=版本、WH_NO=仓号、CHK_MAN=审核注记、SPC=成品规格；TF_BOM.PRD_NO=子件代号、ID_NO=节点号、ZC_NO=制程号码、TW_ID=是否托外、END_DD=终止有效日）。"mrp_no 含 C"类需求落在 `PRD_NO LIKE '%C%'`；MRP_NO 只在 TF_MP1（成品代号）/MF_TW（父货品）等表。结构见 §2
38. **PF_NO（版本）实查全空，版本号在 BOM_NO 的 `->` 后缀**（正式账套 170 个表头 PF_NO 全 NULL，如 `122C010001->01`…`->32`）：取法 `CASE WHEN CHARINDEX('->',BOM_NO)>0 THEN SUBSTRING(BOM_NO,CHARINDEX('->',BOM_NO)+2,20) ELSE ISNULL(PF_NO,'') END`。多版本 BOM 的名称/母件特性/生效截止日/审核人完全相同 → 哪个版本在用不能靠字段判断，需业务确认或反查制令单引用（TF_MO.ID_NO 配方号、TF_MP3.BOM_NO）
39. **正式账套 BOM 只有表头没有表身（限 820 系列 C 级白胚）**：`NAME LIKE '%820%' AND PRD_NO LIKE '%C%'` 命中 84 张白胚，75 张有 BOM、共 170 个表头（70 张×1 + 114C010004/005 各 2 + 122C010001/011001/012001 各 32），TF_BOM 按 BOM_NO 关联 0 行（规模查询 0/0/0，空壳查询把 170 个表头全列出）；9 张未建 BOM（含作废也为空：111C010037/38、113C010029~033、115C010010、122C010003）。⚠️ **全表 COUNT(*) 未跑，不能写成"TF_BOM 全表为空"**——§12 特性模板曾在 DB_003 用 `PATINDEX('%'+品号+'%',TF_BOM.BOM_NO)` 找 BOM 上下层、§6 的 trg_tf_bom_wh103 针对 '%B%' 货品，说明其他账套/货品层级的 TF_BOM 有数据。导出模板的表身列直接写 `d.字段 AS [中文名-TF_BOM.字段]`（LEFT JOIN），不写 CAST(NULL) 占位——有数据后零改动
40. **MF_BOM.PRD_NO 与 BOM_NO 前缀不保证一致**：114C010004/005 各挂 2 个表头，其中一个 BOM_NO 是别人的货号（PRD_NO=114C010004 ↔ BOM_NO=114C011004->01）→ 统计母件按 PRD_NO、展示按 BOM_NO，别用 BOM_NO 前缀反推母件
41. **自定义扩展表 `_Z` 不在 SunSystem..DICT_FLD**：字段定义用 `select * from FACE_FLD where table_name = '表名'`（如 'MF_BOM_Z'），看 FLD_NAME / FLD_TYPE（A=字符 I=整数 $=金额）/ FLD_LEN / REM_GB（简体中文名，REM_TW 繁体）/ FLD_DEFAULT / FLD_NOTNULL；别名中文直接取 REM_GB，仍按 `[中文名-表名.字段]`。MF_BOM_Z 实查：BOM_NO 一对一（命中 1796/1796）、全表 50,256 行；在用字段 PRD_DSC_BM 产品描述（非空 50,235）/ bom_need 产品分析需要 / MO_ML 领料缴库；F_qty/h_qty/F_PRICE/H_PRICE 基本未用
42. **字典查询完整写法 + NOTE 清洗**：`FROM SunSystem..DICT_FLD f WHERE f.FLD_NAME=c.name AND f.TAB_NAME=t.name+'.DB'`（§2、§10.24），中文名在 NOTE；**NOTE 可能含连续空格**（PRDT.KND 实查='大   类'）→ 拼别名前 REPLACE 压缩空白；同一张表用两次时第二个别名加 `_1`（`[名称-PRDT.NAME_1]`），否则结果集重名、Excel 导出被改名（§9.1）
43. **BOM 表头、表身都有 PRD_MARK（货品特征）**：两处都要配 `dbo.GetPrdtMarkDSC(…)` 的 `[特性描述-…]` 列；函数列不 CAST（§10.36），明细量大时先按 (PRD_NO,PRD_MARK) 去重预计算再 JOIN（§10.35）
44. **流程复盘（2026-12-29 白胚 BOM 导出）**：① 没拿到全量数据就把估算当结论（先说"66 张白胚/10 张无 BOM"，实查 84/9；后又把 170 个表头写成 163）→ 数量只报查询结果；② 交付物先写再对照标准，列名用了自拟中文（`[白胚货品代号]`）被指出不符合 §9.1 后整版返工 → **写 SQL 前先读 §9**；③ 表身用 CAST(NULL) 占位是把现状写死，用户指出有数据后要重写 → 占位只保列名、取值走真实字段；④ 长脚本一次性输出两次中途乱码只能作废 → 长代码拆段输出、出现乱码立即停止不续写；⑤ 诊断查询的过滤条件与正式查询不一致（Z3 写宽成 `LIKE '11%C%'`，命中 1796 而非 170）→ 诊断 SQL 复用正式 SQL 的 WHERE；⑥ 用户说"好像只有表头"就当成全表结论 → 范围结论与全表结论分开写，缺的 COUNT(*) 标"未查"
## 11. 提问模板
目标 + 引用章节号（如"特性见§4、函数见§5"）+ 相关行现场数据/报错原文 + 约束（能否改触发器/动历史数据）

## 12. 已验证可用的工具脚本（完整SQL见仓库 snippets/ 目录）
- **重复特性编码排查**：同一货品同一档案下描述重复→列出所有重复编码→按清单位置切片匹配 Prdt1 完整组合→显示各编码库存及换码目标组合。关键点：段位置=(段序-1)*2+1 取2位；"有库存"用 `HAVING SUM(qty)<>0`（§10.21）；保留码与删除码需人工决定
- **重复编码批量删除+核对清单**（已验证）：#del=待删编码（规则：该编码在其档案位置上命中的库存净合计=0 且不是保留码；保留码=有库存优先→库存最大→编码最小）→ #pos 位置命中库存净合计/命中组合数 + #tot 品号总库存 → 核对清单（位置命中库存≠0 即"勿删"）→ 事务内 DELETE PMark_Dsc1（仅 DSC1 层；DSC2/DSC 的删除脚本未提供），手动 COMMIT/ROLLBACK。要点：库存比对只看该档案在 prd_mark 中的 2 位（`SUBSTRING(prd_mark, codepos, 2)=编码`），**不是整串相等**；核对清单里"位置命中库存=0 而品号总库存>0"=库存都挂在别的编码上，可放心删
  - 核对清单**双列对照**（2026-12-24 加）：同时列「待删编码位置命中库存净合计」与「保留编码位置命中库存净合计」。判读：0/>0=可删；0/0=整组都无库存（保留码只是最小编码）；**>0/>0=勿删**，先按上一条做换码；>0/0=不该出现（`#del` 与 `#pos` 口径不一致，停下查）
- **Dsc2 版重复编码批量删除**（中类共用层，2026-12-24 跑通）：键=同 `IDX1`+同 `FLDNAME`+同 `DSC`（**不是 PRD_NO**）；库存命中=该中类下**所有品号 × 各自清单位置**（不同品号 MOB 不同、同一编码位置可能不同）→ 中间结果按「编码×品号×位置」展开后再按 (IDX1,FLDNAME,DSC,code) 汇总；**排除孤儿中类**（`IDX1 IN (SELECT IDX1 FROM PRDT)`）防"一个品号都没命中→库存全0→误删"；删一条影响**整个中类**；`dupcode` 必须落 `#dc` 才能跨语句用（§10.39）
- **全局层(PMark_Dsc)重复/空描述排查**：重复=按 `(FLDNAME,DSC)` 分组 HAVING COUNT(*)>1（注意空串会自成一组，不是真重复）；空描述=`ISNULL(LTRIM(RTRIM(DSC)),'')=''`；删任何全局行前必查上层覆盖 `SELECT 'DSC1',COUNT(*) FROM PMark_Dsc1 WHERE FLDNAME=@f AND LTRIM(RTRIM(VALUE))=@v UNION ALL SELECT 'DSC2',…`——两层都为 0 且库存不命中才可删
- **空描述码的库存命中**（M3 例，2026-12-24）：`list`(PRDT⋈PRD_MARK 取清单)→`seq`→`elems`(codepos=(序号-1)*2+1)→`empt`(空描述码)→`hit`⋈库存，按 code 汇总品号数与净合计。判读：净合计≠0=在用**必须补描述**；=0 且上层无覆盖=可删。输出 841 品号/29 码/6 个有库存（14 件）
- **特性添加模板**（7 个脚本：s3s4扶手脚 / 座背板非pus1s2 / pu座背垫s1s2 / s6s7横档 / s8g9茶几 / 规格尺寸t1 / 新增t4扶手脚(位置)，建议入库 snippets/特性添加/）：每次只改 3 个参数——@r1=型号或名称关键字（如 '708A'、'ZK05'、'9066FS'）、@X1=前特性(材质)、@X2=后特性(颜色)。流程：#ZZLPM2 按名称+PRD_MARK 选成品 → #ZZLPM3 用 `PATINDEX('%'+品号+'%', TF_BOM.BOM_NO)` 找 BOM 上下层货品并 UNION 成品本身 → #ZZLPM5 取各 (prd_no,fldname) 的 MIN(value) 行并用 fnget_mark_value_prd_no 算下一个可用特征值 MX1 → #ZZLTEMP1 拼 DSC1=@X1+'+'+@X2(新+新)、DSC2=原描述前段+'+'+@X2(原材质+新颜色)、DSC3=@X1(仅新前段)（变量 DSC1/DSC2/DSC3=组合/后段/前段描述，与表名 PMARK_DSC1/2/3 无关） → **先 select 预览，确认后取消注释 INSERT**（先查后更新）。插入规则：组合档案←DSC1、前段←DSC3、后段←DSC2；@X1 为空时(T1/T4，以及 pu座背垫的 S1/S2/S1S2——三者描述完全相同)各段都插 DSC2；每段 `NOT EXISTS` 按 (fldname,prd_no,dsc) 防重，排除 '%取消C%' 与纸箱
- 字段中文名查询：SunSystem..DICT_FLD（见 §2 表字典最后一行，含查询模板）

<!-- patch:v1.9:sec12 -->
- **中文列名生成器**（建议入库 `snippets/中文列名生成器.sql`，2026-12 验证）：改 `WHERE t.name IN (…)` 换表；兼容 .DB 后缀、NOTE 清洗（§10.24/25）、TOP(1) 防重、排除重复首列；输出 `SELECT @sql` 另存静态版。配套"缺中文字段清单"：`sys.columns` LEFT JOIN DICT_FLD … WHERE DICT_FLD.TAB_NAME IS NULL（即 NOT EXISTS）。
- **销货单(SA)未结案全字段报表**（已产出静态版，建议入库 `snippets/`）：开头 13 个手写列（业务名称-SALM.NAME / 任务单号-MF_PSS_Z.CU_SO_NO / 单号 / 特性 / 特性描述 / 数量 / 货品代号 / 货品名称 / 仓库 / 出库单号-a.OS_NO / 受订单号-b.OS_NO / 是否结案 / 品名-PRDT.NAME）+ 生成列；筛选 `PS_ID='SA' AND PS_DD∈2026 AND CLS_ID IS NULL AND CHK_MAN IS NULL`。
- **库存说明四态列**：`COUNT(*) OVER (PARTITION BY prd_no,prd_mark,wh)`=1→"单条"否则"合计"；`SUM(qty) OVER (同 PARTITION) < ISNULL(f.qty,0)`→"不够库存"否则"够库存"（PRDT1 先按三键聚合，§10.32）。
- **参与合计的单号及数量**：相关子查询 `STUFF(… FOR XML PATH(''),TYPE).value('.','nvarchar(max)')` 按同键捞单号、`GROUP BY PS_NO` 合并同单多行，拼 `SA2026001(5)，SA2026007(7)`；**子查询 WHERE 是主查询条件的副本，改筛选必须同步改**（2017+ 可用 STRING_AGG WITHIN GROUP）。
- **销货单应收缺口排查四步**（2026-12-24 验证）：①MF_ARP 一单几行（`COUNT(*)` vs `COUNT(DISTINCT BIL_NO)`）②按 ZHANG_ID×ARP_NO 回写状态分组（两边都无/单头有号表无/表有单头无号/不一致）③缺口清单+CROSS APPLY 子表合计（AMT 含税、未税=AMT−TAX）④金额口径对照（AMTN/AMTN_NET/TAX/AMT 各候选公式的一致数，限定税额>0 与外币子集）。坑见 §10.40~43 <!-- patch:v2.3:sec12 -->
- **销货立账补录**（`snippets/销货立账补录.sql`，2026-12-24 已执行，补 1010 行）：Step1 `#补`：`SGN`（SB=−1/其余 1）×`RMB`（CUR_ID 空=1）两个开关算 AMT/AMTN/TAX/AMTN_NET，BIL_DD=`COALESCE(ARP_DD,PS_DD)`，筛选 `PS_ID IN('SA','SB') AND ARP_NO<>'' AND NOT EXISTS(MF_ARP.ARP_NO)` → Step2 核对锚点（SA 1001/SB 9、SB仍为正=0、外币且有税额=0、原币合计 23,121,117.28、外币折算差额 8,790,110.19）→ Step3 TRAN 内 INSERT 26 列（ARP_ID '1'/OPN_ID '2'/BAT_NO ''/REM 英文标记，其余未用列走 NULL）→ Step4 三道核对（应补=实补、逐行 0 差异、SA 5853/SB 88）→ Step5 仍缺数=0 + ERP 应收管理抽查 SA/外币 SA/SB 各一张；回滚 `DELETE … WHERE REM LIKE 'MANUAL REBUILD 2026-12-24%'`
- **生产通知单报废/返工拆分**（2026-12-28 验证，建议入库 `snippets/生产日报报废返工拆分.sql`）：`MF_TZ` LEFT JOIN `ZC_NO`/`DEPT`/`TF_WR`/`MF_WR`/`SALM`，不取字段的 `TF_TZ`、`TZERR` 注释掉保留关系；`OUTER APPLY (SELECT SUM(H.QTY) FROM TZERR H JOIN MY_WH W ON W.WH=H.WH2 WHERE H.TR_NO=D.TR_NO AND H.PRC_ID IN ('1','2') AND W.INVALID='T')` 得报废数量，返工数量 = `D.QTY_LOST − 报废数量`；汇总版先把 TZERR 按 TR_NO 去重合计再 JOIN。对账查询：逐张异常单列出 PRC_ID/WH2/INVALID 与判定结果 <!-- patch:v2.2:sec12 -->
- **白胚 BOM 导出（表头+扩展字段+表身列保留）**（2026-12-29 正式账套验证，建议入库 `snippets/白胚BOM导出.sql`）：`PRDT pm`（NAME LIKE '%820%' AND PRD_NO LIKE '%C%'）→ `JOIN MF_BOM h`（PRD_NO；ISNULL(CANCEL_ID,'')=''）→ `LEFT JOIN MY_WH pw / MF_BOM_Z z（BOM_NO）/ TF_BOM d（BOM_NO）/ PRDT pc / MY_WH cw`；列名按 §9.1（字典 NOTE，同表两次 `_1`），版本列取 BOM_NO 后缀（§10.38），表头+表身各带 货品特征+特性描述；表身当前无数据 → 每个 BOM 1 行、表身列为空，有数据自动展开；9 张未建 BOM 的白胚默认不出现，要列出把 `JOIN MF_BOM` 改 `LEFT JOIN`；做 ERP 报表时去掉 `--`、`/* */` 注释（§10.28），筛选改 `:参数名!描述`（§9）

## 13. 产品型号资料（来源：产品型号配件表（26年1月）.xlsx，建议放仓库 docs/；特性添加时的材质/颜色写法以此为准）
- 型号表为 26 年 1 月旧版，新型号（如 9066FS）以实际为准。5 个 sheet：**主**=型号→配件构成；**包装**=型号→包装方式；**实验椅**=编码→配置；**纸箱规格表**=型号→纸箱规格/纸质；**9066系列产品**=配置表
- 主表配件列：座背板 / PU皮垫 / 扶手 / 脚 / 横档 / 规格(管型) / 安装扣件 / 边条 / 座背板支架 / 茶几板 / 茶几支架 / 横档盖 / 调节脚 / 其他配件。**子型号行只填与基础型号不同的格子，空白=沿用上一行**（原表为合并单元格；如 608S 行只填扶手/脚=不锈钢，708L 行只填扶手/脚=铁，708D 行填座板/背板分体）
- 横档管型：170*91三角管=608/708/709/7077/9078/9066S；80*40方管=629/820G/8201/8202/8207/9072/9076/9096/9101/9202/9500/9505/9066F/阿凡提；80*80六角管=6086/9086/9088/9062/9065/9071/9079G/9077G-80/9066-80/ZK05/ZK09；60*60六角管=730/9073/9075/9079；50*50方管=900/ZK03；9082=141*123三角管；9087=φ95圆管；9061=82*72三角管；9063=100*100六角管(铝)；9501/9503=100*80菱形管；ZK01=T型管；ZK02/SJ9508=110.6*80T型管(铝合金)
- 实验椅：编码 11055001~11055011 共 11 个（SJ-SY05鲸跃 C/D、SJ-SY06萌蛋 C/D、SJ-SY01~04；26 年 1 月表未查到 SJ-SY01 的 C/D 分型、仅 1 个编码，故 2+2+7=11；数据为旧版，以实际为准）；构成=座板/背板/底盘(C=单功能,D=多功能)/气杆(行程 SY05=160、SY01=140、SY02~04=180)/脚踏圈/五星脚/脚轮/螺丝配件包；纸箱 2件包
- 包装要点：座背板按"几人位/件"包装（不加PU 3人位/件、加PU 1人位/件，或 1件包/3件包）；扶手脚=左右+中扶手/脚+配件包；横档装档盖单独包装；茶几板单独包装(2件包)或打包在背板内(629/820G/8201：3背板配1茶几板)；国内外单包装有差异(629/8201/C-50)
- 纸箱规格表：按型号列座背板/扶手脚/横档/配件纸箱的规格与纸质；箱型词：七字、半全搭、全搭、平口、全封、梯形、三角、六角型、半封；纸质：K=K加强双坑140克、A=A加强双坑140/125克、A=A加强单坑125克、K=A加强双坑125克

## 14. 变更记录
- v1.0～v1.2：初始版本（§4 特性体系结构与解析规则、§5 函数清单、§12 工具脚本索引）；当时未留独立变更记录，内容以 §4.2/§5 标注的"v1.2"为准 <!-- patch:v2.1:v1 -->
- v1.3：MY_WH 校正仓库角色；撤销"脏仓库码"结论；'' 从订单仓清单删除
- v1.4：A1_12 源码入库（父行 mrp_no 须为空）；fn_get_dsc 源码确认；全库触发器地图；锁表/SP 对象；负库存与 os_id 分布
- v1.5：mo_a12/a2/trg_tf_bom_wh103 源码入库；发现制令单链有 DEFAULT 兜底而 MRP 链没有（两链不一致根源）；mo_a12 单行门槛；TRIGGER_LOG/tf_bom_wh103_audit 日志表
- v1.6：单据ID对照表(§2.1：OS_ID/PS_ID/MLID/IJ_ID 各表不同，BIL_ID=转入单)；字典修正(§2.2：TF_MP1.NUMBER 非"母编号"、母件信息在 ID_NO；TF_MP2.MRP_NOS=母件货品)；权限要点(§2.3)；SH_PRDT1/SPC_PSWD/CUST/INDX/MARK/PRDT_BARCODE/TF_MP0 入库；ufn_GetMatchedE1Value；PRDT.KND；现存量口径；**触发器修改议题搁置**
- v1.7：**SunSystem..DICT_TAB/DICT_FLD 官方数据字典**入库(§2，表名带.DB后缀，含查询模板)；Prdt1 qty=0 行→"有库存"须看数量(§10.22)；§12 工具脚本索引
- v1.8：更正"沙发族 MOB"误标→组合档案 MOB(a1/a5/a11/a6)对应**纯数字成品编码**；特性添加模板(7脚本/3参数/先查后更新/三处同步)入库 §12；fnget_mark_value_prd_no；重复编码批量删除+核对清单入库 §12；新增 §13 产品型号资料(配件表/包装/纸箱/实验椅)；章节重排：12=工具脚本、13=产品资料、14=变更记录<!-- patch:v1.9:sec14 -->
- v1.9：**中文列名规范**入库（§9.1）；§10.23~36 新坑（字典`[√]`截断别名、.DB 静默回退、REPLACE 括号、动态SQL行号分流、`--`注释吃JOIN、varchar截断、PS_ID串单、PRDT1三键、特性值定长串、UDF性能、nvarchar返回值）；GetPrdtMarkDSC 源码解读入库（§5）；PS_ID 六单别实查、OS_NO 口径验证（§2）；§12 生成器+销货单报表+库存说明+参与合计单号
- v2.0：**应收体系入库**（§2：MF_ARP 结构 / BIL_ID=来源单别 / 一单一行 / AR·AP 单号规则、MF_PSS↔MF_ARP 关联与 ARP_NO·ARP_DD 回写、立帐栏位 ZHANG_ID/CHK_FULL_PAY/付款条件、TF_PSS.AMT 含税口径）；2026-12-24 应收缺口事件（AR260102001～AR260319017 丢失→手工重建 1010 行）；§10.40~47（LEFT JOIN 退化、聚合套子查询、0=0 假一致、关联键先核实、同义列名、含税口径、SELECT * 列序、补录固定动作）；§12 缺口排查四步 + 销货立账补录脚本；v1.9 遗留在 §2.3 之后的 4 行表格归位到 §2 表 <!-- patch:v2.0:sec14 -->
- v2.1：按 46 条审校意见修订——§2.1 补 SD=销货折让（MF_PSS 共 6 单别）、TD 顺序、JH 计划生产单；§2 新增 _Z 扩展字段表（cu_so_no=生产任务单号），MF_PSS OS_NO 口径加 PS_ID='SA' 前提、OS_ID 同名不同义、MF_POS/TF_POS 都有 OS_ID；§3 结案字段按表不同（close_id/CLS_ID/CLOSE_ID）；§4.2/§5 明确 zzl_fn_parse_pmark_value 目标档案须存在于清单、三层描述只在一层命中、PRD_MARK 逻辑定长物理可短、GetPrdtMarkDSC 需 MOB_ID+IDX1；§4.5/§10.15 "采购空/托工有值"改为历史现象 + _Z 开关；§4.6 缺则补建；§6 禁用触发器标注旧版；§8 受订已出、107 上级仓=0000、虚拟仓有库存正常、PU 车间两编码；§10 编号去重重排（原重复 24/25/26→27/28/29，其后顺延；**历史记录中的 §10.x 编号以本版为准**）、like '%B%' 不误伤成品、NUMBER 尾缀 _001、DSC1-only 说明；§12 PU→S1/S2/S1S2、⟕ 改标准写法；§13 SJ-SY06、实验椅 11 编码、型号表旧版；结构：去掉包裹全文的 ``` 围栏、合并被硬换行截断的行、§2 表格 4 行与 §5 GetPrdtMarkDSC 行归位 <!-- patch:v2.1:sec14 -->
- v2.2：**生产通知单/日报/异常单体系入库**（§2：MF_TZ/TF_TZ、MF_WR/TF_WR、TZERR 结构与关键字段，TZERR.WH2=入库仓库，MY_WH.INVALID=废品仓否）；§8 生产日报口径（生产量=QTY_FIN、不合格量=QTY_LOST 含报废+返工、报废判定、返工=不合格−报废）；§10.50~53（不取字段的表注释不删、LEFT JOIN 明细翻倍、不合格量≠报废量、WH2/MY_WH 列名）；§12 报废/返工拆分脚本 <!-- patch:v2.2:sec14 -->

- v2.3：**结构修复**——v2.0/v2.1 补丁的定位缺陷（insert_before_section 把内容插到本节标题之前=上一节末尾），导致 §10 的 10 条坑落在 §9.1 末尾、§12 的 2 条脚本落在 §11 末尾；已移回并连续重编 §10=1~53（v2.0 八条 40~47、v2.1 两条 48~49、v2.2 四条 50~53）；修正 §4.7 表头粘连、`<NULL>` 被 HTML 解析吞掉、§10.x 引用（§2 的 §10.30→29、§10.36~44→40~47、§10.45~48→50~53）。预览“43 之后不显示”的根因=列表重编号+上述错位，非内容丢失 <!-- patch:v2.3:sec14 -->
- v2.4：**BOM 体系入库**（§2：MF_BOM/TF_BOM/MF_BOM_Z 结构、BOM 无 MRP_NO、PF_NO 实查全空→版本在 BOM_NO 的 '->' 后缀、WH_NO→MY_WH、820 系列 C 级白胚 170 个表头无表身）；§9.1 补充（同表两次加 `_1`、`_Z` 表中文取 FACE_FLD.REM_GB、NOTE 空格清洗）；§10.37~44（BOM 7 条 + 流程复盘）；§12 白胚 BOM 导出模板；**字典统一写 `SunSystem..DICT_FLD` 且 TAB_NAME 带 `.DB`，自定义字段定义统一写 `select * from FACE_FLD where table_name = '表名'`**
