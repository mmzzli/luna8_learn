# CURRICULUM.md — 从经典密码到抗量子密码 + Thales Luna 8

> 导师 agent 请先读 `AGENTS.md`。本文件中"测验（导师用答案）"部分**不要提前展示给学员**。
> 标注 **【待核实】** 的内容必须联网核实后再讲。

## 总览

| 阶段 | 模块 | 主题 | 语言 | 预计时长* | 产出 |
|---|---|---|---|---|---|
| A | M0 | 环境搭建 + 经典知识摸底 | Node.js | 0.5 天 | 可用环境、摸底得分 |
| A | M1 | 量子威胁模型：什么会坏、什么不会 | Node.js | 1 天 | 个人系统风险清单 |
| A | M2 | 格密码最小数学（LWE / Module-LWE） | Node.js | 2 天 | 玩具 LWE 加密实验 |
| A | M3 | ML-KEM（FIPS 203）——替代 ECDHE | Node.js | 2–3 天 | 跨实现互操作实验 |
| A | M4 | ML-DSA（FIPS 204）——替代 ECDSA/EdDSA | Node.js | 3 天 | 签名实验 + ML-DSA 证书 |
| A | M5 | 哈希签名：SLH-DSA、LMS/HSS、XMSS | Node.js | 1.5 天 | 状态复用攻击演示 |
| A | M6 | PQ 时代的对称密码与 KDF / 混合组合器 | Node.js | 1 天 | 混合 KEM → AES-256-GCM |
| A | M7 | 混合协议：PQ-TLS 1.3 与 PKI | OpenSSL CLI | 1.5 天 | 本地 PQ-TLS 握手抓包 |
| A | M8 | PQ 下的 HD 钱包：BIP32 / SLIP-0010 的困境 | Node.js | 2 天 | 硬化派生 ML-DSA 原型 |
| 过渡 | R0 | Rust 速成（只学本课用得到的） | Rust | 3–5 天 | 用 Rust 重写 M3/M4/M6 实验 |
| B | M9 | PKCS#11 v3.2 与 Luna PQC API | Rust | 3 天 | PQC PKCS#11 代码 |
| B | M10 | Luna S700 → Luna 7.9+ PQC → Luna 8 | Rust + cmu | 2 天 | 差异表 + HSM 实验手册 |
| B | M11 | 迁移、合规与架构 | 文档 | 1 天 | 迁移方案文档 |
| B | M12 | 毕业项目 + 期末考试 | Rust | 5–7 天 | 完整混合签名/密钥服务 |

\* 按每天 1–1.5 小时估算，总计约 6–8 周。

**为什么分两种语言**：每个阶段只攻克一个新难点。
- 阶段 A 用 Node.js：改一行代码毫秒级出结果，注意力 100% 放在算法和协议上。
- R0 单独学 Rust：用 Rust 重写**已经懂的**算法实验，只和语法、编译器打交道。
- 阶段 B 用 Rust：密码学和 Rust 都不再是障碍后，专心攻克 PKCS#11 / Luna FFI 和生产级工程。

**主线**：每个 PQC 算法都按「经典对应物 → 直觉 → 标准接口与参数 → 动手 → Luna 上怎么用」五步走。

---

## M0 环境搭建 + 经典知识摸底

### 目标
- 环境可运行 OpenSSL ≥ 3.5 的 PQC 算法和 Node.js 教学库。
- 确认学员经典知识的真实水平，记录薄弱点。

### 步骤
1. OpenSSL：
   ```bash
   brew install openssl@3
   OPENSSL=/opt/homebrew/opt/openssl@3/bin/openssl
   $OPENSSL version                       # 需要 >= 3.5
   $OPENSSL list -kem-algorithms          # 应看到 ML-KEM-512/768/1024
   $OPENSSL list -signature-algorithms | grep -i -E "ml-dsa|slh-dsa"
   ```
2. Node.js（阶段 A 全程使用）：
   ```bash
   brew install node            # 需要 >= 24；也可以用 nvm / fnm
   node --version
   cd labs && npm init -y && npm pkg set type=module
   npm install @noble/post-quantum @noble/curves @noble/hashes
   npm install -D typescript @types/node
   ```
   - 运行 TypeScript：`node file.ts`（Node ≥ 24 内置类型剥离）；不支持时用 `npx tsx file.ts`。
   - 测试：`node --test`（内置 `node:test` + `node:assert/strict`，不装额外框架）。
   - 导师：确认以下 API 并写进 `notes/m00_env.md`（**以 node_modules 里的 `.d.ts` 为准**，不同版本参数顺序可能不同）：
     - `@noble/post-quantum`：`ml_kem768.keygen(seed?)`、`encapsulate`、`decapsulate`；`ml_dsa65.keygen(seed?)`、`sign`、`verify`（含 context 选项）；`slh_dsa_sha2_128s` 等。
     - `node:crypto` 对 ML-KEM / ML-DSA 的原生支持（`generateKeyPairSync('ml-dsa-65')`、`crypto.encapsulate` 等）从哪个 Node 版本开始提供【待核实】。
3. Rust **暂不安装**，到 R0 再装。
4. 写 `labs/m00_env/check_env.ts`：打印 OpenSSL、Node 版本和各库版本，完成一次 ML-KEM-768 和 ML-DSA-65 的最小往返。

### 验收
- `node labs/m00_env/check_env.ts` 全部 OK。

### 摸底测验（导师用答案）
1. ECDHE 为什么提供前向保密？→ 每次会话用临时密钥对，用完销毁；长期私钥泄露也无法还原过去的会话密钥。
2. ECDSA 两次签名使用同一个 k 会怎样？→ 可由两个签名直接解出私钥（PS3、早期比特币钱包事故）。
3. Ed25519 如何避免 k 复用问题？→ nonce 由私钥派生值与消息哈希确定性生成。
4. AES-GCM 同一密钥下 nonce 复用的后果？→ 密钥流复用，泄露明文异或；并可恢复 GHASH 认证密钥 H，从而伪造任意消息。
5. BIP32：泄露 xpub + 任意一个非硬化子私钥会怎样？→ 可反推父私钥（kpar = kchild − IL）。
6. SLIP-0010 中 Ed25519 为什么只支持硬化派生？→ Ed25519 私钥经过哈希/clamping 扩展，标量与种子的关系不具备 BIP32 所需的加法同态，无法安全地做公钥派生。
7. Luna 上 `CKA_SENSITIVE=TRUE` 与 `CKA_EXTRACTABLE=FALSE` 各自含义？→ 前者：属性值不能明文读出；后者：不能被 wrap 导出。
8. Luna 克隆（cloning）的前提条件？→ 源和目标属于同一克隆域（cloning domain），且策略允许克隆。

得分写入 PROGRESS.md；错题对应知识点在后续模块中重点衔接。

---

## M1 量子威胁模型：什么会坏、什么不会

### 目标
能准确说出每种经典算法在量子计算下的命运，以及为什么"加密比签名更急"。

### 讲解要点
- **Shor 算法**：多项式时间解决整数分解和离散对数 → RSA、DH、ECDH(X25519)、ECDSA、EdDSA、**secp256k1** 全部被攻破。椭圆曲线的位数越小反而越容易被量子攻击（所需逻辑量子比特数少于同等安全级别的 RSA）。
- **Grover 算法**：暴力搜索只有平方加速，且难以并行 → AES-128 理论上降到约 64 位但实际代价极高；**AES-256 足够**。SHA-256 / SHA-384、HMAC、HKDF 基本不受影响。
- **"先存储，后解密"（HNDL）**：攻击者今天录下 ECDHE 流量，未来再解密 → **机密性现在就有风险**。签名只在 CRQC（能破解密码的量子计算机）出现之后才能被伪造 → 但**长寿命信任根**（根 CA、固件签名密钥、链上地址）必须提前迁移。
- **Mosca 不等式**：x（数据需保密的年限）+ y（迁移所需年限）> z（CRQC 出现的年限）→ 现在就该开始迁移。
- **区块链视角**：比特币 P2PK 和复用地址公钥已暴露；P2PKH/P2WPKH 在花费前只暴露哈希；**xpub 泄露 = 所有子公钥暴露**。
- **官方时间线**（导师需联网核实最新版本）：NIST IR 8547（草案中计划 2030 年后弃用、2035 年后禁用量子脆弱算法）；NSA CNSA 2.0 各类系统的过渡时间表。

### 实验 `labs/m01_inventory/`
- 导师引导学员列出自己工作中涉及的系统（钱包、TLS、代码签名、HSM 上的密钥……）。
- 生成 `inventory.md` 表格：资产 | 算法 | 用途（机密性/认证） | 数据或密钥寿命 | 量子风险等级 | 目标 PQC 算法。
- 🧑 学员动手：写 `mosca.ts`，输入 x、y、z，输出是否已处于风险期，并为表中每一行打分。

### 验收
- inventory.md 至少 5 行，每行风险判断合理（导师逐行点评）。

### 测验（导师用答案）
1. 为什么替换 ECDHE 比替换 ECDSA 更紧急？→ HNDL：今天截获的密文未来可解；签名伪造需要攻击者在签名仍有效时拥有 CRQC。
2. AES-256-GCM 需要被替换吗？→ 不需要；Grover 只带来平方加速，256 位密钥仍有约 128 位量子安全强度。
3. 量子时代 xpub 为什么更敏感？→ xpub 可推出所有非硬化子公钥，Shor 可由公钥算出私钥 → 整棵子树私钥沦陷。
4. SHA-256 被量子破解了吗？→ 没有；原像攻击约 2^128（Grover），碰撞的量子算法实际优势有限。
5. 某数据需保密 15 年，迁移需 5 年，估计 CRQC 在 12 年内出现，结论？→ 15 + 5 = 20 > 12，已处于风险期，应立即开始迁移。

---

## M2 格密码最小数学（够用即可）

### 目标
建立 LWE 直觉，理解 ML-KEM / ML-DSA 中"噪声""模多项式环""失败概率""拒绝采样"从何而来。

### 讲解要点
- 类比：ECC 难题是"已知 P = k·G，求 k"；**LWE 难题是"已知 (A, b = A·s + e)，求 s"**，其中 e 是小噪声。没有 e 时用高斯消元即可解出 s；**噪声就是安全性的来源**。
- **Module-LWE**：矩阵元素不再是整数，而是环 R_q = Z_q[X]/(X^256 + 1) 上的多项式；模块秩 k 越大越安全（ML-KEM-512/768/1024 对应 k = 2/3/4）。
- ML-KEM 的 q = 3329；ML-DSA 的 q = 8380417；两者 n = 256。
- **NTT**（数论变换）≈ 模 q 意义下的 FFT，用来加速多项式乘法。只需要知道它的作用。
- **中心二项分布**：用来采样小噪声。
- **解密失败概率**：噪声太大时解密可能出错；ML-KEM 把它压到天文数字级别的低（ML-KEM-768 约 2^-164）。
- **压缩**：丢掉低位比特来减小密文——这也是噪声的一部分。

### 实验 `labs/m02_toy_lwe/`（纯 TypeScript，小参数；注意用 `number` 即可，q 很小不会溢出，模运算要处理 JS 负数取模）
1. 实现 Regev 风格的单比特加密：n=16、m=32、q=257（导师可调整）。
   - KeyGen：随机 A、小 s、小 e，b = A·s + e mod q
   - Enc(bit)：随机 0/1 向量 r，u = rᵀA，v = rᵀb + bit·⌊q/2⌋
   - Dec：判断 v − u·s 更接近 0 还是 q/2
2. 🧑 学员动手 A：令 e = 0，用模 q 高斯消元**从公钥直接恢复 s** → 体会"没有噪声就没有安全"。
3. 🧑 学员动手 B：逐步加大噪声范围，统计 10000 次加解密的失败率并画表 → 理解失败概率与参数的权衡。
4. 实现 Z_q[X]/(X^n + 1) 上的多项式乘法（n=8），验证 X^n ≡ −1（负循环卷积）。

### 验收
- `node --test labs/m02_toy_lwe` 通过：正常参数下 1000 次往返 0 失败；e=0 时攻击脚本能 100% 恢复 s。

### 测验（导师用答案）
1. LWE 中 e 的作用？→ 让 A·s + e 无法用线性代数直接求解；同时它也是解密失败的根源。
2. ML-KEM-512/768/1024 的主要区别？→ 模块秩 k = 2/3/4（以及噪声和压缩参数），对应 NIST 安全级别 1/3/5。
3. 为什么 PQC 的公钥比 ECC 大得多？→ 公钥是 k 个含 256 个系数的多项式（模 q），而不是一个曲线点。
4. NTT 在其中扮演什么角色？→ 把多项式乘法从 O(n²) 降到 O(n log n)。

---

## M3 ML-KEM（FIPS 203）——ECDHE 的替代者

### 目标
理解 KEM 与 DH 的本质区别、ML-KEM 的结构与参数，能用两种实现互操作。

### 讲解要点
- **KEM 接口**：`KeyGen() → (ek, dk)`；`Encaps(ek) → (K, c)`；`Decaps(dk, c) → K`，K 为 32 字节。
  对比 ECDHE：DH 是对称的"双方各出一份公钥"；KEM 是非对称的"一方出公钥，另一方返回密文"。KEM **不支持**静态-静态 DH、密钥致盲等 DH 特有技巧。
- **结构**：K-PKE（IND-CPA 公钥加密）+ Fujisaki–Okamoto 变换 → IND-CCA2 安全的 KEM。
  - Encaps：随机 m → (K, r) = G(m ‖ H(ek)) → c = K-PKE.Enc(ek, m, r)
  - Decaps：解出 m′ → **重新加密**比对 → 不一致时返回 K̄ = J(z ‖ c)（**隐式拒绝**：不报错，而是返回一个伪随机密钥）
- **密钥由种子生成**：KeyGen 由 d、z（各 32 字节）确定性派生。Luna 存储 64 字节 d‖z 种子作为私钥（出处：`luna-sim/corpus/md/Content/sdk/extensions/pqc/ML-KEM_programming_guide.md`，"Wrapped Private Key Format PKCS#8"一节）。
- **参数与尺寸（字节）**：

| 参数集 | NIST 级别 | ek（公钥） | dk（私钥） | 密文 | 共享密钥 |
|---|---|---|---|---|---|
| ML-KEM-512 | 1 | 800 | 1632 | 768 | 32 |
| ML-KEM-768 | 3 | 1184 | 2400 | 1088 | 32 |
| ML-KEM-1024 | 5 | 1568 | 3168 | 1568 | 32 |

  对比 X25519：公钥 32 字节，共享密钥 32 字节。
- FIPS 203 规定的**输入校验**（ek 模数检查、dk 哈希检查）；NIST SP 800-227 对 KEM 使用的建议（共享密钥必须经过 KDF、密钥组合器等）。
- **Luna 文档细节**：`CKM_ML_KEM` 的最小/最大"key length (bits)"写作 800 / 1568，实际对应的是公钥**字节数**——训练学员细读厂商文档。

### 实验 `labs/m03_mlkem/`
1. `roundtrip.ts`：用 `@noble/post-quantum` 完成三个参数集的往返，并断言尺寸与上表一致；再用固定 64 字节种子验证 KeyGen 是确定性的。
2. `openssl_cli.sh`：
   ```bash
   $OPENSSL genpkey -algorithm ML-KEM-768 -out dk.pem
   $OPENSSL pkey -in dk.pem -pubout -out ek.pem
   $OPENSSL pkeyutl -encap -pubin -inkey ek.pem -out ct.bin -secret ss_sender.bin
   $OPENSSL pkeyutl -decap -inkey dk.pem -in ct.bin -secret ss_receiver.bin
   cmp ss_sender.bin ss_receiver.bin && echo MATCH
   ```
   （导师先用 `$OPENSSL pkeyutl -help` 确认参数名。）
3. 🧑 学员动手——**隐式拒绝**：篡改 ct 的 1 个字节后再 decaps → 预测：报错还是返回不同的密钥？运行验证，并解释这样设计的原因（防止选择密文攻击中的错误预言机）。
4. 🧑 学员动手——**跨实现互操作**：从 OpenSSL 的 ek.pem 中提取原始 1184 字节 ek（去掉 SubjectPublicKeyInfo 头），用 `@noble/post-quantum` 封装，再用 OpenSSL 解封装，两边共享密钥必须一致。若当前 Node 版本的 `node:crypto` 已支持 ML-KEM，再加一组 noble ↔ node:crypto 互操作。
5. 可选：从 NIST ACVP-Server 仓库取 ML-KEM 测试向量，做已知答案测试（KAT）。

### 验收
- 互操作实验共享密钥一致；篡改实验返回不同密钥且无异常；`node --test` 通过。

### 测验（导师用答案）
1. KEM 和 DH 最大的接口差异？→ DH 双方对称交换公钥；KEM 是一方公钥 + 另一方密文，非对称、一次性。
2. 隐式拒绝是什么，为什么需要？→ 解封装失败时返回 J(z‖c) 而不是报错，避免泄露"密文是否有效"给 CCA 攻击者。
3. ML-KEM-768 在 TLS 中客户端要多发多少字节？→ ek 1184 字节（相比 X25519 的 32 字节）；服务器返回 1088 字节密文。
4. Luna 存储的 ML-KEM 私钥形式？→ 64 字节 d‖z 种子（也可能是展开后的私钥），见 ML-KEM 编程指南。
5. 为什么 ML-KEM 的共享密钥还要再过 KDF？→ SP 800-227 建议；与其他秘密组合、做上下文绑定、派生多把密钥。

---

## M4 ML-DSA（FIPS 204）——ECDSA / EdDSA 的替代者

### 目标
理解 ML-DSA 的签名流程、hedged 与确定性签名、上下文字符串、pre-hash 变体和 external μ，并会在 OpenSSL 中签发 ML-DSA 证书。

### 讲解要点
- **Fiat–Shamir with Aborts**（与 Schnorr/EdDSA 对比）：
  随机掩码 y → w = A·y → 挑战 c = H(μ ‖ w1) → z = y + c·s1 → 若 z 太大（会泄露私钥信息）则**拒绝并重来**。
  期望循环次数：ML-DSA-44 ≈ 4.25、ML-DSA-65 ≈ 5.1、ML-DSA-87 ≈ 3.85（FIPS 204 参数表）。
- **μ 的构造**：μ = H(tr ‖ M′)，tr = H(pk)。
  - 纯 ML-DSA：M′ = 0x00 ‖ len(ctx) ‖ ctx ‖ M
  - HashML-DSA：M′ = 0x01 ‖ len(ctx) ‖ ctx ‖ OID ‖ PH(M)
  - **上下文字符串 ctx**（≤ 255 字节）用于域分离。
- **External μ**：客户端自己算 μ，HSM 只负责签名 → 适合大消息或流式数据。Luna 提供 `CKM_EXTMU_ML_DSA`（出处：`sdk/mechanisms/CKM_EXTMU_ML_DSA.md`、`sdk/extensions/pqc/PQC_external_hash.md`）。
- **Hedged 与确定性**：rnd = 32 字节随机数（hedged）或全 0（确定性）。Luna 默认生成 hedged 签名，可通过 `CK_SIGN_ADDITIONAL_CONTEXT` 中的 hedgeVariant 指定（出处：`ML-DSA_programming_guide.md`）。
  对比：ECDSA 的 k 复用灾难、RFC 6979、EdDSA 的确定性 nonce 及其故障注入风险。
- **密钥由种子生成**：KeyGen 由 32 字节 ξ 确定性派生；Luna 私钥对象有 `CKA_SEED`。
- **尺寸（字节）**：

| 参数集 | NIST 级别 | 公钥 | 私钥 | 签名 |
|---|---|---|---|---|
| ML-DSA-44 | 2 | 1312 | 2560 | 2420 |
| ML-DSA-65 | 3 | 1952 | 4032 | 3309 |
| ML-DSA-87 | 5 | 2592 | 4896 | 4627 |

  对比 Ed25519：公钥 32、签名 64；secp256k1 ECDSA：公钥 33（压缩）、签名约 71（DER）或 64。
- **失去的经典特性**（对区块链开发者很重要）：没有公钥恢复（ecrecover），必须随签名一起传公钥；没有类似 Schnorr/MuSig 的简单聚合；门限 ML-DSA 仍处于研究阶段。

### 实验 `labs/m04_mldsa/`
1. `sign_verify.ts`：用 `@noble/post-quantum` 跑三个参数集，断言尺寸。
2. 🧑 学员动手——上下文：用 ctx="A" 签名、ctx="B" 验签 → 预测结果。
3. 🧑 学员动手——hedged 与确定性：同一消息签两次，比较签名是否相同（两种模式各做一次）。
4. `rejection_count.ts`：统计 500 次签名的平均拒绝循环次数，与 FIPS 204 的期望值对比（noble 未暴露计数：导师可以把 noble 的 ml-dsa 源码复制到实验目录并插桩，或用大量签名耗时分布间接估计）。
5. `openssl_cert.sh`：生成 ML-DSA-65 密钥和自签名 X.509 证书，`$OPENSSL x509 -text -noout` 查看；与 ECDSA P-256 证书比较文件大小。
6. 🧑 学员动手——跨实现互操作：OpenSSL 签名 → 提取原始公钥 → `@noble/post-quantum` 验签（注意 OpenSSL 默认的 ctx 为空、使用纯 ML-DSA）。

### 验收
- 互操作验签通过；拒绝循环统计与期望值误差 < 15%；`node --test` 通过。

### 测验（导师用答案）
1. ML-DSA 为什么要"拒绝并重来"？→ 若不拒绝，z 的分布会依赖私钥 s1，泄露私钥。
2. 上下文字符串的作用？→ 域分离：同一把密钥用于不同协议时，签名不能被跨协议挪用。
3. 为什么 HSM 需要 external μ 机制？→ 大消息不必整体传入 HSM；客户端算 μ（含 tr），HSM 只做核心签名。
4. secp256k1 能做而 ML-DSA 做不到的、对以太坊很关键的特性？→ 从签名恢复公钥（ecrecover）。
5. ML-DSA-65 签名比 Ed25519 大多少倍？→ 3309 / 64 ≈ 52 倍。
6. Luna 默认生成 hedged 还是确定性签名？如何强制确定性？→ hedged；hedgeVariant = CKH_DETERMINISTIC_REQUIRED。

---

## M5 哈希签名：SLH-DSA、LMS/HSS、XMSS

### 目标
理解只依赖哈希函数的签名方案，以及**有状态签名**对 HSM 运维的颠覆性影响。

### 讲解要点
- **一次性签名**：Lamport → Winternitz（WOTS）。同一把一次性密钥签两条消息会被伪造。
- **Merkle 树**把大量一次性密钥组织成一个公钥 → **LMS / XMSS**（SP 800-208）；多层树 → **HSS / XMSS^MT**。
  - **有状态**：必须记住哪些叶子已经用过；状态复用 = 灾难。
  - SP 800-208 要求在硬件密码模块内生成密钥并签名，禁止导出私钥。
  - CNSA 2.0 指定 LMS/XMSS 用于软件/固件签名。
- **Luna 事实**（出处：`sdk/extensions/pqc/LMS_and_HSS.md`、`post_quantum_algorithms.md`）：
  - Luna 固件 7.8.9+ 支持 HSS；
  - HSS 私钥**不能克隆、备份/恢复，不能放入 HA 组**；不要在 HA 虚拟槽上生成 HSS 密钥；
  - 私钥模板不能是可导出或非敏感的。
  - 对比：ML-DSA / ML-KEM 密钥**可以**克隆、备份并用于 HA（固件 7.9.0+）。
- **SLH-DSA（FIPS 205，原 SPHINCS+）**：无状态，但签名很大且签名慢；"s"变体签名小但慢，"f"变体签名快但大。例：SLH-DSA-SHA2-128s 签名 7856 字节，128f 签名 17088 字节，公钥均为 32 字节。
  Luna 7 文档的机制列表中未见 SLH-DSA；Luna 8 是否支持 →【待核实】。

### 实验 `labs/m05_hashsig/`
1. `lamport.ts`：用 `@noble/hashes` 的 SHA-256 实现 Lamport OTS。🧑 学员动手：用同一密钥签两条不同消息，然后**伪造第三条消息**的签名（混合两次签名中泄露的私钥片段）。
2. `slhdsa_bench.sh`：用 OpenSSL 测试 SLH-DSA-SHA2-128s / 128f 的签名与验签耗时和签名大小，与 ML-DSA-65、Ed25519 对比制表。
3. 可选：在 `lamport.ts` 基础上实现一个只有 8 个叶子的玩具 Merkle 签名（类 LMS），把状态（下一个叶子索引）存入 JSON 文件，模拟"从旧备份恢复导致状态回滚"，展示同一叶子被用两次并完成伪造。
4. 🧑 学员动手——设计题：既然 Luna 上的 HSS 密钥不能备份，固件签名系统如何做灾备？（提示：HSS 多层树，顶层密钥给多台 HSM 上各自生成的子树签名；或在信任锚中预置多把独立公钥。）写成 `notes/m05_hss_dr.md`。

### 验收
- Lamport 伪造成功；基准表完整；灾备设计经导师点评。

### 测验（导师用答案）
1. 为什么 LMS 状态不能回滚？→ 回滚后会重复使用一次性密钥，攻击者可伪造签名。
2. Luna 上 HSS 密钥能否放入 HA 组？→ 不能（不可克隆，因此无备份、无 HA）。
3. SLH-DSA 相比 ML-DSA 的优势和代价？→ 只依赖哈希的安全假设（保守）；签名大、签名慢。
4. CNSA 2.0 推荐用什么做固件签名？→ LMS 或 XMSS（有状态哈希签名）。

---

## M6 PQ 时代的对称密码与 KDF / 混合组合器

### 目标
把 KEM 输出安全地接入学员熟悉的 HKDF + AES-GCM，并掌握混合密钥组合方法。

### 讲解要点
- 对称部分基本不变：**AES-256-GCM**；CNSA 2.0 要求 SHA-384 / SHA-512。
- 复习 GCM 限制：96 位 nonce；随机 nonce 时单把密钥约 2^32 条消息上限；GCM 不具备密钥承诺（key commitment）特性（与量子无关，但在多接收方/混合场景中重要）。
- **混合 KEM 组合器**：ss = KDF(ss_pq ‖ ss_classical ‖ 上下文/记录)。只要其中一个组件安全，整体就安全。
  - TLS 混合方案：直接拼接（ML-KEM 的共享密钥在前），再进入 TLS 1.3 密钥调度。
  - X-Wing（IETF 草案）：把 X25519 的密文和公钥也纳入组合哈希。导师联网核实草案现状。
- 为什么要把记录（ek、ct）绑定进 KDF：防止组件被替换或重放。

### 实验 `labs/m06_hybrid_kem/`
`hybrid.ts`：X25519（`@noble/curves`）+ ML-KEM-768（`@noble/post-quantum`）→ HKDF-SHA384（`@noble/hashes`）(ss_mlkem ‖ ss_x25519, info = SHA-384(ek_x ‖ ek_m ‖ ct_x ‖ ct_m)) → AES-256-GCM（`node:crypto`，含 AAD）加解密。
- 测试：正常往返；🧑 学员动手：替换其中一个组件的密文、篡改 AAD、复用 nonce 检测（应拒绝）——每一项先预测再运行。

### 验收
- `node --test labs/m06_hybrid_kem` 全部通过，至少 5 个负面测试。

### 测验（导师用答案）
1. 为什么迁移期推荐混合而非纯 PQ？→ PQC 实现和分析尚年轻；混合方案在两者之一被攻破时仍安全；也满足合规要求（导师补充 BSI/ANSSI 与 NSA 的不同立场，需核实）。
2. 混合组合时为什么要把密文和公钥放进 KDF？→ 绑定上下文，防止替换或混合攻击。
3. 是否需要把 AES-GCM 换成别的算法？→ 不需要，使用 256 位密钥即可。

---

## M7 混合协议：PQ-TLS 1.3 与 PKI

### 目标
亲手跑通一次 PQ 混合 TLS 握手，并理解 PKI 迁移中的尺寸问题。

### 讲解要点
- **X25519MLKEM768**（TLS 码点 0x11EC）：客户端 key_share 1216 字节（1184 + 32），服务器 1120 字节（1088 + 32）。还有 SecP256r1MLKEM768、SecP384r1MLKEM1024。导师核实 IETF 草案 draft-ietf-tls-ecdhe-mlkem 的最新状态。
- 主流浏览器和 Cloudflare 已默认启用混合密钥交换；OpenSSL 3.5 默认组中包含 X25519MLKEM768（导师核实）。
- ClientHello 变大后可能超过单个 TCP 包 → 某些中间设备会出问题。
- **签名侧更难**：证书链里每个证书都有公钥 + 签名，ML-DSA 会让握手增加数 KB。
  方案：纯 ML-DSA 证书、复合签名（IETF LAMPS composite signatures 草案）、双证书；研究方向：KEMTLS。

### 实验 `labs/m07_pqtls/`
1. 用 OpenSSL 签发 ML-DSA-65 根 CA → ML-DSA-65 服务器证书。
2. `$OPENSSL s_server -cert ... -key ... -groups X25519MLKEM768 -accept 8443 -www`
3. `$OPENSSL s_client -connect localhost:8443 -groups X25519MLKEM768 -CAfile ca.pem -msg`，从输出确认协商组和签名算法，并找到 key_share 长度。
4. 🧑 学员动手：把服务器限制为只接受 X25519，客户端只发 X25519MLKEM768 → 预测结果；再测 HelloRetryRequest 场景。
5. 可选（需网络）：连一个已部署 PQ 的公网站点，观察协商组。

### 验收
- 握手日志截图/片段中能指出：协商组 X25519MLKEM768、证书签名 ML-DSA-65、key_share 尺寸。

### 测验（导师用答案）
1. X25519MLKEM768 中共享密钥的拼接顺序？→ ML-KEM 共享密钥在前，X25519 在后。
2. PQ-TLS 中，密钥交换和证书签名哪个先大规模部署？为什么？→ 密钥交换：应对 HNDL，且只需两端升级；证书涉及整个 PKI 生态。
3. 复合签名与双证书的区别？→ 复合签名：一张证书里组合两种算法的公钥/签名；双证书：两条独立证书链。

---

## M8 PQ 下的 HD 钱包：BIP32 / SLIP-0010 的困境

### 目标
彻底理解为什么经典 HD 派生无法平移到 PQC，以及硬化派生的可行替代方案。

### 讲解要点
- 复习 BIP32 非硬化派生：child_pk = parent_pk + IL·G —— 依赖椭圆曲线群的**加法同态**；xpub 观察钱包由此而来。
- ML-DSA 公钥 t = A·s1 + s2 要求 s1、s2 的系数都很小。把"父私钥 + tweak"相加会让系数变大，破坏签名的正确性和安全性 → **不存在简单的公钥派生**。学界有带深度限制的格基 HD 方案研究——导师联网检索并注明为研究阶段。
- **硬化派生可以平移**：ML-DSA 的 KeyGen 由 32 字节 ξ 确定 →
  `I = HMAC-SHA512(key = chain_code, data = 0x00 ‖ parent_seed ‖ ser32(i))`，`child_seed = I[0:32]`，`child_chain = I[32:64]`，`(pk, sk) = ML-DSA.KeyGen_internal(child_seed)`。
  这是**教学方案，不是标准**。
- **Luna 现状**（出处：`sdk/extensions/BIP32.md`、`sdk/extensions/SLIP_10.md`、`sdk/mechanisms/CKM_BIP32_*.md`）：
  - `CKM_BIP32_MASTER_DERIVE` / `CKM_BIP32_CHILD_DERIVE`，固件 7.3.0+，**非 FIPS 认可**，支持 secp256k1；
  - BIP32 密钥只能在支持 BIP32 的固件之间克隆/备份；
  - Luna 7 文档中没有 PQC 版 HD 派生机制。Luna 8 →【待核实】。
- 若要在 HSM 内实现 PQ-HD：可考虑由派生出的种子通过 `C_CreateObject` / unwrap 创建带 `CKA_SEED` 的 ML-DSA 私钥对象（ML-DSA 编程指南提到 CKA_SEED / CKA_VALUE 至少提供一个）。FIPS 模式下是否允许 →【待核实】。
- **区块链现状**：比特币 BIP-360（P2QRH 等）及以太坊的 PQ 路线讨论——导师联网核实最新状态，并讨论签名尺寸对区块空间的影响。

### 实验 `labs/m08_pqhd/`
1. `slip10_ed25519.ts`：用 `@noble/hashes`（HMAC-SHA512）+ `@noble/curves`（ed25519）实现 SLIP-0010 的 Ed25519 派生，**通过官方测试向量 1**（seed `000102030405060708090a0b0c0d0e0f`）——这是学员熟悉的内容，作为基准。
2. `pqhd_mldsa.ts`：实现上面的硬化派生 ML-DSA-65（`ml_dsa65.keygen(child_seed)`）；支持路径 `m/44'/9999'/0'/0'`；非硬化索引直接抛出异常。
3. 测试：确定性（同种子同路径 → 同密钥）、不同路径 → 不同密钥、派生出的密钥能正常签名/验签；生成 `test_vectors.json`（种子、路径、child_seed、chain_code、公钥 SHA-256）。**这份向量会在 R0 / M12 用来验证 Rust 实现与 Node 实现结果完全一致。**
4. 🧑 学员动手——反证实验：尝试"父私钥系数 + 小 tweak"构造子私钥，展示签名失败或范数越界，从而理解为何没有 xpub。

### 验收
- SLIP-0010 官方向量通过；PQ-HD 测试全部通过；学员能口头解释为何没有 PQ xpub。

### 测验（导师用答案）
1. BIP32 公钥派生依赖的数学性质？→ 椭圆曲线群上的加法同态：(k + t)·G = K + t·G。
2. 为什么 ML-DSA 不能这样做？→ 私钥必须是小系数向量，相加会增大范数，破坏正确性/安全性；而且公钥中含有误差项 s2。
3. 没有 xpub 对交易所/托管意味着什么？→ 不能只靠 xpub 生成收款地址做观察钱包，需要预生成公钥列表或在线派生服务。
4. Luna 的 BIP32 机制是否 FIPS 认可？→ 否。

---

## R0 Rust 速成（阶段 A → 阶段 B 的过渡）

### 目标
只学本课程用得到的 Rust，用 Rust **重写阶段 A 中已经理解的实验**。这样学员只和语法、编译器打交道，不同时学新的密码学概念。

### 讲解要点（按需讲，不追求全面）
- 工具链：`rustup`、`cargo new / add / build / test / doc`、Cargo workspace、`clippy`、`rustfmt`。
- 所有权与借用：用"密钥对象谁拥有、谁只读借用"来类比；`&[u8]`、`Vec<u8>`、`[u8; 32]` 的区别。
- 错误处理：`Result`、`?`、`thiserror`（库）/ `anyhow`（二进制）。
- trait 与泛型：够读懂 RustCrypto API 即可（`KeyInit`、`Signer`/`Verifier`、`Encapsulate`/`Decapsulate`）。
- 密钥安全习惯：`zeroize`、常量时间比较（`subtle`）。
- FFI 预习（为 M9 铺垫）：`extern "C"`、`#[repr(C)]` 结构体、裸指针、`unsafe` 的边界、用 `libloading` 动态加载 `.so`。

### 推荐 crate（导师在 docs.rs / crates.io 核实最新版本与 API 后再用）
| 用途 | crate |
|---|---|
| ML-KEM / ML-DSA / SLH-DSA（教学） | RustCrypto `ml-kem`、`ml-dsa`、`slh-dsa` |
| 生产向实现 | `aws-lc-rs`（ML-KEM 已稳定；ML-DSA 是否仍在 unstable feature 下【待核实】） |
| 经典算法 | `x25519-dalek`、`ed25519-dalek`、`k256` |
| KDF / 哈希 / AEAD | `hkdf`、`hmac`、`sha2`、`aes-gcm` |
| 工具 | `hex`、`rand`、`zeroize`、`anyhow`、`thiserror`、`serde_json` |
| PKCS#11（M9 起） | `cryptoki`（及 `cryptoki-sys`）、`libloading` |

### 实验 `labs/r0_rust/`（Cargo workspace 成员）
1. `mlkem_roundtrip`：用 Rust 重写 M3 的往返 + 尺寸断言 + 篡改密文的隐式拒绝测试。
2. `mldsa_sign`：用 Rust 重写 M4 的签名/验签，包含 context 负面测试。
3. `hybrid_kem`：用 Rust 重写 M6 的 X25519 + ML-KEM-768 → HKDF-SHA384 → AES-256-GCM。
4. 🧑 学员动手——**跨语言互操作**（本模块的核心验收）：
   - Node 生成的 ML-DSA 公钥 + 签名 → Rust 验签通过；反之亦然。
   - Node 封装的 ML-KEM 密文 → Rust 解封装，共享密钥一致。
   - Rust 实现 M8 的硬化派生，结果与 `labs/m08_pqhd/test_vectors.json` 完全一致。
5. FFI 热身：用 C 写一个只有两个函数的小动态库（其中一个接收 `#[repr(C)]` 结构体指针并回填缓冲区长度，模仿 PKCS#11 的"先问长度再取数据"风格），用 Rust + `libloading` 调用。

### 验收
- `cargo test --workspace` 全部通过；`cargo clippy -- -D warnings` 无警告；跨语言互操作全部一致。

### 测验（导师用答案）
1. 为什么密钥类型应该实现 `Zeroize` / `ZeroizeOnDrop`？→ 离开作用域时主动清零内存，减少密钥残留（core dump、swap、内存复用）。
2. `#[repr(C)]` 的作用？→ 保证结构体字段顺序和对齐与 C ABI 一致，否则 Rust 可能重排字段。
3. 比较 MAC/共享密钥时为什么不用 `==`？→ 可能提前退出，产生时序侧信道；应使用常量时间比较。
4. `unsafe` 块里编译器不再替你保证什么？→ 裸指针有效性、别名规则、生命周期、FFI 函数签名正确性——由程序员自己保证。

---

## M9 PKCS#11 v3.2 与 Luna PQC API

### 目标
在学员已懂 PKCS#11 的基础上，只学 PQC 增量，并写出可在 Luna 上运行的代码。

### 讲解要点（只讲增量）
- PKCS#11 v3.2 新增：密钥类型 `CKK_ML_KEM`、`CKK_ML_DSA`、`CKK_SLH_DSA`；属性 `CKA_PARAMETER_SET`、`CKA_SEED`、`CKA_ENCAPSULATE`、`CKA_DECAPSULATE`；函数 `C_EncapsulateKey` / `C_DecapsulateKey`；签名参数 `CK_SIGN_ADDITIONAL_CONTEXT`（hedgeVariant + context）。导师核实 v3.2 的正式发布状态。
- **Luna 7.9 的实现差异**（出处：`ML-KEM_programming_guide.md` 的 "PKCS#11 Status"）：开发时规范仍是草案 → Luna 提供**专有的 `CA_EncapsulateKey` / `CA_DecapsulateKey`**。新固件/客户端是否已支持标准 `C_*` 函数 →【待核实】。
- Luna 头文件常量（出处：同上 "PKCS#11 Constants"）：`CKK_ML_KEM 0x49`、`CKM_ML_KEM 0x17`、`CKM_ML_KEM_KEY_PAIR_GEN 0xf`、`CKA_PARAMETER_SET 0x61d`、`CKA_ENCAPSULATE 0x633`、`CKA_DECAPSULATE 0x634`、`CKP_ML_KEM_512/768/1024 = 1/2/3`。ML-DSA 常量从 `ML-DSA_programming_guide.md` 中读取。
- 机制族：`CKM_ML_DSA_KEY_PAIR_GEN`、`CKM_ML_DSA`、`CKM_HASH_ML_DSA`、`CKM_HASH_ML_DSA_SHA256/384/512/SHA3_*/SHAKE*`、`CKM_EXTMU_ML_DSA`、`CKM_HSS_KEY_PAIR_GEN`、`CKM_HSS`（见 `sdk/mechanisms/mechanism_summary_7-10-0.md`）。
- 私钥包装：PKCS#8 格式（`sdk/extensions/pqc/ml_private_key_wrapping.md`）。
- 生成密钥时只有 `CKA_PARAMETER_SET` 是必需的（放在**公钥**模板里）。

### 实验 `labs/m09_pkcs11/`（Rust）
1. 学员整理速查卡 `notes/m09_pkcs11_pqc.md`：新属性/机制 → 含义 → 在 S700 上的经典对应物（如 CKA_PARAMETER_SET ↔ CKA_EC_PARAMS）。
2. **先评估 `cryptoki` crate**：导师核实当前版本是否已内置 ML-DSA / ML-KEM 的机制、属性和 `C_EncapsulateKey`【待核实】。
   - 若已支持 → 标准部分直接用 `cryptoki`；
   - 若未支持 → 用 `Mechanism::VendorDefined` / 原始属性类型传入数值常量，或下沉到 `cryptoki-sys` 自己构造。
3. crate 结构：
   - `luna_pqc::consts`：从本地语料库摘录的常量，每个常量注释里写出处文件。
   - `luna_pqc::ffi`：**唯一允许 `unsafe` 的模块**，用 `libloading` 从 `libCryptoki2_64` 中加载 Luna 专有函数。
   - `luna_pqc::session`：安全的高层封装（RAII 关闭 session、登录、错误码转 `thiserror` 枚举）。
4. `bin/mldsa_sign`：
   - 后端 A：软件令牌。导师先核实 Kryoptic 等软件 PKCS#11 令牌对 ML-DSA/ML-KEM 的支持情况；不可用时说明并跳过。SoftHSMv2 只能用于经典算法回顾。
   - 后端 B：Luna（库路径从环境变量 `PKCS11_LIB` 读取，Linux 常见路径 `/usr/safenet/lunaclient/lib/libCryptoki2_64.so`【待核实】）。
   - 功能：生成 ML-DSA-65 密钥对 → 签名（支持传入 context 和 hedgeVariant）→ 读取公钥 `CKA_VALUE` → **在 HSM 之外验签**（Rust `ml-dsa` crate、OpenSSL，以及阶段 A 的 Node 脚本三方交叉验证）。
5. `bin/mlkem_encap`：通过 `ffi` 模块调用 `CA_EncapsulateKey` / `CA_DecapsulateKey`（`#[repr(C)]` 结构体和函数签名严格按 `ML-KEM_programming_guide.md`）；拿到的共享密钥句柄用于派生 AES 密钥并加解密一条消息。另写一个软件侧对照：HSM 外用 Rust `ml-kem` 封装、HSM 内解封装。
6. 所有 Luna 相关代码都要优雅地处理 `CKR_MECHANISM_INVALID` / `CKR_FUNCTION_NOT_SUPPORTED`，并提示"固件版本可能低于 7.9.0"。
7. 若 Luna Client 不支持 macOS【待核实】：在 macOS 上用后端 A 开发，再在 Linux 客户端主机上 `cargo build --release` 跑后端 B。

### 验收
- 至少一个后端跑通 ML-DSA 签名 + 外部验签；`cargo test` 通过（需要硬件的测试用 `#[ignore]` 标记，在 Luna 主机上用 `cargo test -- --ignored` 运行）；Luna 后端代码通过导师审查（学员在实验分区实际运行后贴回输出）。

### 测验（导师用答案）
1. 生成 ML-KEM 密钥对时唯一必需的属性是什么，放在哪个模板？→ CKA_PARAMETER_SET，放在公钥模板。
2. Luna 7.9 为什么用 CA_EncapsulateKey 而不是 C_EncapsulateKey？→ 开发时 PKCS#11 3.2 仍为草案，因此先提供专有实现。
3. CKA_SEED 能否用 C_GetAttributeValue 读出？→ 不能，它是敏感属性。
4. Luna 文档中 CKM_ML_DSA 的"最小 key length 1312"实际指什么？→ ML-DSA-44 公钥的字节数。

---

## M10 Luna S700 → Luna 7.9+ PQC → Luna 8

### 目标
基于学员已有的 S700 经验，掌握 Luna 上的 PQC 运维，并厘清 Luna 8 的真实差异。

### 讲解要点
- **关键认知**：S700 是 Luna Network HSM 7。只要固件 ≥ 7.9.0，就已支持 ML-KEM / ML-DSA；≥ 7.8.9 支持 HSS（出处：`post_quantum_algorithms.md`）。**很多 PQC 练习不必等 Luna 8。**
- 检查固件和客户端版本的命令：导师从本地语料库的 lunash/lunacm 文档中查出准确语法再给出。
- **cmu 生成 PQC 密钥**（出处：`Utilities/cmu/cmu_generatekeypair.md`）：`-keyType` 可取 `MLKEM`、`MLDSA`、`HSS`；相关参数 `-mldsaparamset`、`-mlkemparamset`、`-hssparams`、`-encap`、`-decap`。完整示例见 `sdk/extensions/pqc/example_CMU_ML-DSA_HA_V0-slot.md`。
- **V0 与 V1 分区**对 PQC 密钥克隆、备份和 SKS 的影响（见 `ML-DSA_example_create_backup_restore.md`、`ML-KEM_example.md`、`admin_partition/scalable_key_storage-10_migration.md`）。
- 克隆协议在 PQC 混合模式下的变化（`ML-KEM_programming_guide.md` 中的 "Key cloning Protocol in PQC hybrid mode"、`admin_partition/Cloning_Protocol_version_4_CPv4/`）。
- **Luna 8 研究任务**（导师必须联网，每格附 URL 或标【待核实】）：

| 维度 | Luna 7（S700，固件 7.9/7.10） | Luna 8 |
|---|---|---|
| 硬件/密码处理器 | | |
| 固件/客户端版本线 | | |
| PQC 算法（ML-KEM、ML-DSA、HSS/LMS、XMSS、SLH-DSA、FN-DSA） | | |
| FIPS 140-3 认证状态及级别 | | |
| PQC 性能（每秒操作数） | | |
| PQC 密钥的克隆/备份/HA | | |
| 与 Luna 7 的互通（克隆、Backup HSM、HA 混合组） | | |
| 管理接口（lunash、REST、Crypto Command Center） | | |
| 标准 PKCS#11 3.2 函数支持 | | |
| 外形规格（网络/PCIe/USB/云） | | |

  产出 `notes/m10_luna7_vs_luna8.md` 和 `notes/open_questions.md`（向 Thales SE 提问的清单）。
- 没有硬件时的练习途径：Thales DPoD Luna Cloud HSM 试用（导师核实当前是否提供及其 PQC 支持情况）。

### 实验 `labs/m10_luna_runbook/`（导师写手册，学员在**实验分区**执行）
`runbook.md`，每一步写清：目的 → 命令 → 预期输出 → 失败排查 → 回滚：
1. 确认固件/客户端版本与分区类型（V0/V1）。
2. cmu 生成 ML-DSA-65 密钥对，列出属性。
3. 使用 M9 的 Rust 程序签名，在 HSM 外用 OpenSSL 验签。
4. cmu 生成 ML-KEM-768 密钥对，使用 M9 的 Rust 程序完成 encaps/decaps。
5. 生成 HSS 密钥，**尝试克隆/备份 → 观察预期中的拒绝**，并记录错误码。
6. （若有 Backup HSM / V1 分区）备份并恢复 ML-DSA 密钥，用恢复后的密钥签名、外部验签。
7. （若有 HA 组）在 HA 虚拟槽生成 ML-DSA 密钥，确认所有成员可见（参照官方示例）。

### 验收
- 差异表每格都有出处或【待核实】；学员贴回至少第 1–5 步的真实输出，导师逐条解读。

### 测验（导师用答案）
1. S700 要用 ML-DSA，最低需要什么固件？→ 7.9.0。
2. 在 HA 环境中部署 HSS 签名密钥会遇到什么问题？→ HSS 不能克隆，不应在 HA 虚拟槽上生成，含 HSS 私钥的分区不应加入 HA 组。
3. cmu 生成 ML-KEM 密钥对的 keyType 取值？→ MLKEM。
4. 举出 Luna 8 中你仍然【待核实】的三项，并说明会如何核实。→ 开放题，看思路是否严谨。

---

## M11 迁移、合规与架构

### 目标
能为一个真实系统写出可执行的 PQC 迁移方案。

### 讲解要点
- 密码资产清点 / CBOM（密码物料清单）；**密码敏捷性**设计（算法标识、版本化、可插拔后端）。
- 合规：FIPS 140-3 及 CAVP 算法证书（ML-KEM、ML-DSA）；NIST IR 8547；CNSA 2.0（ML-KEM-1024、ML-DSA-87、AES-256、SHA-384、LMS/XMSS）；欧洲 BSI/ANSSI 对混合模式的态度（导师核实）。
- 性能与容量：签名/密文尺寸对带宽、存储和区块空间的影响；HSM 吞吐量规划（ML-DSA 与 ECDSA 的签名速度对比，用 M10 实测或厂商数据）。
- 分阶段策略：先密钥交换（HNDL）→ 长寿命信任根和固件签名（LMS/ML-DSA）→ 业务签名 → 下线经典算法。

### 实验
学员撰写 `notes/m11_migration_plan.md`：场景为"基于 Luna S700 的数字资产托管平台迁移到 PQ 混合架构，并评估 Luna 8"。
必须包含：资产清单、风险排序、目标算法、阶段与里程碑、HSM 方案（S700 升级到 7.9+ 还是换 Luna 8）、回滚方案、KPI、未决问题。
导师评分（满分 100）：完整性 30 / 技术正确性 40 / 可执行性 20 / 风险意识 10。

---

## M12 毕业项目 + 期末考试

### 项目：PQ 混合签名与密钥传输服务 `labs/m12_capstone/`（Rust）

**功能要求**
1. **`Signer` / `Kem` trait 抽象**，至少两个后端：软件（RustCrypto 或 aws-lc-rs）和 PKCS#11（软件令牌或 Luna，复用 M9 的 `luna_pqc` crate）。
2. **混合双签**：secp256k1-ECDSA（或 Ed25519）+ ML-DSA-65；验签策略为"两者都必须通过"；序列化格式带算法标识和版本号（体现密码敏捷性）。
3. **混合密钥传输**：X25519 + ML-KEM-768 → HKDF-SHA384（绑定记录）→ AES-256-GCM。
4. **PQ-HD**：集成 R0 中 Rust 版的硬化派生（必须通过 M8 的 `test_vectors.json`）。
5. **固件签名演示**：HSS/LMS（软件或 Luna），包含状态管理说明。
6. 对外接口：CLI（`clap`）或小型 HTTP 服务（`axum`）任选其一。
7. 基准测试：用 `criterion` 测各操作耗时，并与阶段 A 的 Node 实现对比制表。

**质量要求**
- `cargo test` 覆盖：KAT、往返、负面测试（篡改、错误 ctx、替换组件、降级攻击——去掉其中一个签名后验签必须失败）、与 Node 实现的跨语言互操作测试。
- `cargo clippy -- -D warnings` 无警告；密钥类型实现 `Zeroize`；`unsafe` 只出现在 FFI 模块且全部有 `// SAFETY:` 注释。
- 文档：`DESIGN.md`、`THREAT_MODEL.md`（STRIDE 或攻击树）、`BENCHMARK.md`。

**评分（满分 100）**：功能 35 / 安全性正确性 30 / 测试 20 / 文档 15；≥ 80 分通过。

### 期末考试
导师从 M1–M11 的测验和讲解要点中出 20 题（含 4 道设计题），一次一题，≥ 80% 通过；未通过的知识点回到对应模块复习。

---

## 附录 A：参考资料（导师引用前请确认链接有效）

| 资料 | 地址 |
|---|---|
| FIPS 203 ML-KEM | https://csrc.nist.gov/pubs/fips/203/final |
| FIPS 204 ML-DSA | https://csrc.nist.gov/pubs/fips/204/final |
| FIPS 205 SLH-DSA | https://csrc.nist.gov/pubs/fips/205/final |
| NIST SP 800-208（LMS/XMSS） | https://csrc.nist.gov/pubs/sp/800/208/final |
| NIST SP 800-227（KEM 建议） | https://csrc.nist.gov/pubs/sp/800/227/final |
| NIST IR 8547（迁移时间线） | https://csrc.nist.gov/pubs/ir/8547/ipd |
| NIST ACVP 测试向量 | https://github.com/usnistgov/ACVP-Server |
| Open Quantum Safe（liboqs） | https://openquantumsafe.org |
| @noble/post-quantum（阶段 A） | https://github.com/paulmillr/noble-post-quantum |
| @noble/curves · @noble/hashes | https://github.com/paulmillr/noble-curves · https://github.com/paulmillr/noble-hashes |
| RustCrypto ml-kem / ml-dsa / slh-dsa（阶段 B） | https://github.com/RustCrypto/KEMs · https://github.com/RustCrypto/signatures |
| aws-lc-rs | https://github.com/aws/aws-lc-rs |
| cryptoki（Rust PKCS#11） | https://github.com/parallaxsecond/rust-cryptoki |
| The Rust Book（R0） | https://doc.rust-lang.org/book/ |
| SLIP-0010 | https://github.com/satoshilabs/slips/blob/master/slip-0010.md |
| BIP 仓库（含 BIP-360） | https://github.com/bitcoin/bips |
| Luna HSM 7 文档 | https://thalesdocs.com/gphsm/luna/7/docs/network/ |
| Luna 7 本地语料库 | `/Users/jacob/workspace/antigravity/luna-sim/corpus/md/Content/` |
| Luna 8 文档 | 【待核实：导师联网查找 thalesdocs.com 上的 Luna 8 文档入口】 |

## 附录 B：本地语料库中与本课程相关的关键文件

```
sdk/extensions/pqc/post_quantum_algorithms.md        # 总览：固件版本与克隆/HA 能力
sdk/extensions/pqc/ML-KEM_programming_guide.md       # ML-KEM 常量、CA_Encapsulate/DecapsulateKey
sdk/extensions/pqc/ML-DSA_programming_guide.md       # ML-DSA 属性、hedge、上下文
sdk/extensions/pqc/PQC_external_hash.md              # external μ / 外部哈希
sdk/extensions/pqc/LMS_and_HSS.md                    # HSS 限制（不可克隆）
sdk/extensions/pqc/ml_private_key_wrapping.md        # PKCS#8 私钥包装
sdk/extensions/pqc/ML-DSA_example_create_backup_restore.md
sdk/extensions/pqc/ML-KEM_example.md
sdk/extensions/pqc/example_CMU_ML-DSA_HA_V0-slot.md
sdk/extensions/pqc/ML-DSA_examples_csr_44-65-87.md
sdk/extensions/BIP32.md · sdk/extensions/SLIP_10.md
sdk/mechanisms/CKM_ML_*.md · CKM_HASH_ML_DSA*.md · CKM_EXTMU_ML_DSA.md · CKM_HSS*.md
sdk/mechanisms/mechanism_summary_7-10-0.md
Utilities/cmu/cmu_generatekeypair.md
```

## 附录 C：术语表

| 术语 | 含义 |
|---|---|
| CRQC | 能破解现有公钥密码的量子计算机 |
| HNDL | 先存储，后解密 |
| KEM | 密钥封装机制 |
| LWE / MLWE | 带误差学习问题 / 模块版本 |
| FO 变换 | Fujisaki–Okamoto，把 CPA 安全的加密变成 CCA 安全的 KEM |
| 隐式拒绝 | 解封装失败时返回伪随机密钥而不是报错 |
| Hedged 签名 | 签名随机数混合了新鲜随机数和确定性输入 |
| μ（mu） | ML-DSA 中对公钥哈希 + 消息的哈希，真正被签名的值 |
| 有状态签名 | 必须记录已用一次性密钥的签名方案（LMS/XMSS） |
| CBOM | 密码物料清单 |
