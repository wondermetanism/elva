# eLva: Separating Data Custody from Delivery Processing in Email Distribution

eLva：メール配信におけるデータ保有と送信処理の分離アーキテクチャ

**Technical Architecture Disclosure · Version 1.0.0**  
**Official record and English/Japanese PDFs:** [Zenodo, DOI 10.5281/zenodo.25378470](https://doi.org/10.5281/zenodo.25378470)

eLva separates custody of the authoritative mailing list and message drafts from delivery processing. The customer manages the encrypted master and uses customer-controlled service accounts for delivery. Delivery-related information may be processed or retained outside the master file.

eLvaは、顧客が管理する名簿・原稿の暗号化正本と、顧客自身の契約する基盤で行う送信処理を分ける設計です。送信関連の情報は正本の外でも処理・保持され得ます。

Conceived and designed by Hirofumi Kureha (HiRO). [ORCID](https://orcid.org/0009-0006-6182-534X)  
Developed by WonderMetanism Inc., an independent technology R&D company.

Copyright © 2026 Hirofumi Kureha (HiRO). All rights reserved.  
Licensed and administered by WonderMetanism Inc.

No PDF copies, product code, binaries or internal implementation specifications are hosted here. No license to the eLva product or its implementation technology is granted. See [COPYRIGHT.md](COPYRIGHT.md).

**Citation:** Kureha, Hirofumi. *eLva: Separating Data Custody from Delivery Processing in Email Distribution*. Technical Architecture Disclosure, v1.0.0. https://doi.org/10.5281/zenodo.25378470

[WonderMetanism Inc.](https://www.wonder-metanism.com/) · [eLva product page](https://www.wonder-metanism.com/products/elva)
