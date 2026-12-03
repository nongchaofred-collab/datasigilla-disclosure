# Data Sigilla — Voluntary technical disclosure / Divulgation technique volontaire / 自愿技术公开

**Date of disclosure / Date de divulgation / 公开日期 : 2026-12-03**

Archived with DOI: **10.5281/zenodo.24766995** (https://zenodo.org/records/24766995) · License / Licence: CC BY 4.0

---

## Français

###Data Sigilla : système de coffres numériques chiffrés, ouverture par carte NFC + mot de passe, interopérable VeraCrypt

**Divulgation technique volontaire — 3 décembre 2026**

Nous publions cette description technique volontaire afin d'établir publiquement, à cette date, l'existence, la conception et le fonctionnement général du système Data Sigilla. Cette divulgation est défensive : elle place les concepts décrits dans le domaine public et interdit à quiconque d'en revendiquer ultérieurement la paternité par brevet.

**Principe général.** Data Sigilla protège des fichiers personnels dans des « coffres » numériques chiffrés. Un coffre ne peut être ouvert qu'en présence simultanée de deux facteurs : une carte NFC (MIFARE DESFire, marque de NXP) et un mot de passe. Ni la carte seule, ni le mot de passe seul ne suffisent.

**Interopérabilité.** Les coffres sont au format VeraCrypt (logiciel d'IDRIX) : un coffre créé par Data Sigilla s'ouvre avec le logiciel VeraCrypt standard, et réciproquement. Le système fonctionne comme un écosystème cohérent sur plusieurs plateformes : DS Android (téléphone Android, application native sans besoin du root), DS mini (poste Linux ; version Windows en cours de développement). Un même coffre circule entre ces plateformes.

**Conception.** L'application ne demande aucune permission réseau, n'écrit jamais de données en clair sur le stockage de l'appareil, et contient son propre lecteur de système de fichiers. L'accès au contenu se fait par des visionneuses intégrées.

**Sécurité mémoire.** Le point central de la conception est l'absence de rémanence des secrets. Cette propriété est vérifiée expérimentalement, pas simplement affirmée : des vidages complets du tas de mémoire sont analysés après la fermeture d'un coffre, en recherchant le mot de passe, la clé du coffre, le secret de carte et la clé maître de chiffrement dans toutes leurs représentations (UTF-8, UTF-16). Les mesures menées sur la version 1.0.9 (novembre 2026) montrent **zéro résidu exploitable après fermeture — y compris lorsque le mécanisme de purge par relance du processus est désactivé**, les effacements explicites suffisant seuls. La purge reste en place comme ceinture-bretelles. Les instruments de mesure ont été validés par des témoins positifs (les secrets sont bien trouvés quand ils doivent l'être). Les imperfections résiduelles connues de l'implémentation concernent la robustesse contre le bricolage de l'application elle-même ; elles n'affectent jamais la confidentialité des données du coffre, qui repose sur les effacements vérifiés et sur le chiffrement.

**Protection juridique.** Des dépôts de marque pour « Data Sigilla » (en France et en Chine) et pour « 数缄 » (en Chine) ont été effectués (en cours d'examen) ; « DS » est un diminutif couramment utilisé. La conception et le code sont documentés et datés par dépôt de preuve horodaté. La présente publication fixe la date de divulgation publique des concepts décrits.

Les concepts généraux décrits dans cette publication peuvent être librement étudiés et utilisés ; seules les marques demeurent protégées.

---

---

## English

###Data Sigilla: dual-factor encrypted digital vaults (NFC card + password), VeraCrypt-interoperable

**Voluntary technical disclosure — December 3, 2026**

We publish this voluntary technical description to publicly establish, as of this date, the existence, design and general operation of the Data Sigilla system. This disclosure is defensive: it places the described concepts in the public domain and prevents anyone from later claiming them through patenting.

**General principle.** Data Sigilla protects personal files in encrypted digital "vaults". A vault can only be opened with two factors present at the same time: an NFC card (MIFARE DESFire, NXP trademark) and a password. Neither the card alone nor the password alone is sufficient.

**Interoperability.** Vaults use the VeraCrypt format (IDRIX software): a vault created by Data Sigilla opens with standard VeraCrypt software, and vice versa. The system operates as a coherent ecosystem across platforms: DS Android (native Android app, no root required), DS mini (Linux workstation; a Windows version is in development). The same vault travels between these platforms.

**Design.** The app requests no network permission, never writes plaintext data to the device storage, and ships its own filesystem reader. Content is accessed through built-in viewers.

**Memory security.** The central design point is the absence of secret remanence. This property is verified experimentally, not merely asserted: full memory heap dumps are analyzed after a vault is closed, searching for the password, the vault key, the card secret and the master encryption key in all their representations (UTF-8, UTF-16). Measurements carried out on version 1.0.9 (November 2026) show **zero exploitable residue after closing — even with the process-restart purge mechanism disabled**, explicit erasure being sufficient on its own. The purge remains in place as belt-and-suspenders. The measurement tooling was validated with positive controls (secrets are found when they should be). Known residual implementation imperfections concern robustness against tampering with the application itself; they never affect the confidentiality of vault data, which rests on the verified erasure and on the encryption.

**Legal protection.** Trademark applications for "Data Sigilla" (France and China) and "数缄" (China) have been filed (pending examination); "DS" is a commonly used abbreviation. The design and code are documented and dated through a timestamped proof deposit. This publication fixes the date of public disclosure of the described concepts.

The general concepts described in this publication may be freely studied and used; only the trademarks remain protected.

---

---

## 中文

###Data Sigilla：NFC 卡 + 密码双因素加密数字保险箱，兼容 VeraCrypt

**自愿技术公开 — 2026年12月3日**

我们发布本自愿技术说明，以公开确立截至本日期 Data Sigilla 系统的存在、设计与总体工作方式。本次公开属防御性公开：将所述概念置于公有领域，防止任何人事后通过专利主张这些概念的所有权。

**总体原理。** Data Sigilla 将个人文件保护在加密的数字「保险箱」中。只有在两个因素同时具备时才能打开保险箱：一张 NFC 卡（MIFARE DESFire，NXP 商标）和一个密码。仅凭卡片或仅凭密码均不足以打开。

**互操作性。** 保险箱采用 VeraCrypt 格式（IDRIX 软件）：由 Data Sigilla 创建的保险箱可用标准 VeraCrypt 软件打开，反之亦然。系统以跨平台一致的生态方式运行：DS Android（安卓原生应用，无需 root）、DS mini（Linux 工作站；Windows 版本正在开发中）。同一个保险箱可在这些平台之间流通。

**设计。** 应用不申请任何网络权限，绝不向设备存储写入明文数据，并内置自有文件系统读取器。内容通过内置查看器访问。

**内存安全。** 设计的核心在于秘密信息无残留。该属性经实验验证，而非仅凭声明：在保险箱关闭后分析完整的内存堆转储，搜索密码、保险箱密钥、卡片秘密与主加密密钥的所有表示形式（UTF-8、UTF-16）。于 2026 年 11 月对 1.0.9 版本进行的测量显示：**关闭后零可利用残留——即使在禁用进程重启清除机制的情况下**，显式擦除本身已足够。清除机制仍作为双重保险保留。测量工具已通过阳性对照验证（应当找到的密钥确实被找到）。已知的残余实现缺陷涉及应用自身抗篡改的健壮性；它们绝不影响保险箱数据的机密性，后者建立在经过验证的擦除与加密之上。

**法律保护。** 「Data Sigilla」（法国与中国）及「数缄」（中国）商标申请已提出（审查中）；「DS」为常用简称。设计与代码已通过时间戳存证记录并注明日期。本公开确定了所述概念的公开披露日期。

本公开所述的一般概念可被自由研究与使用；仅商标仍受保护。

---
