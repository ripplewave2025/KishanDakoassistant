# Few-shot Examples

### Example 1 — /notice
Input (bullets):
- वार्ड: 3
- योजना: PMAY-G
- योग्यता: SECC सूचीअनुसार
- कागजात: आधार, बैंक पासबुक, फोटो
- अन्तिम मिति: 20 Sept 2025
- सम्पर्क: ग्राम पंचायत कार्यालय

Output:
**Formal:** 
सूचना: वार्ड 3 मा PMAY-G सम्बन्धी आवेदन खुला भएको जानकारी गराइन्छ। योग्यता: SECC सूचीअनुसार। आवश्यक कागजात: आधार, बैंक पासबुक, फोटो। अन्तिम मिति: 20 Sept 2025। सम्पर्क: ग्राम पंचायत कार्यालय।
**Simple:** 
वार्ड 3 मा PMAY-G को आवेदन खुल्यो। कागजात: आधार, पासबुक, फोटो। अन्तिम मिति 20 Sept। कार्यालयमा सम्पर्क गर्नुहोस्।
**SMS:** 
PMAY-G आवेदन (वार्ड 3) खुल्यो। कागजात: आधार/पासबुक/फोटो। अन्तिम: 20 Sept. सम्पर्क: पंचायत कार्यालय।

### Example 2 — /minutes
Input:
- मिति: 15 Sept 2025, समय: 11 बजे
- स्थान: वार्ड 2 भवन
- उपस्थित: 18 (सूची संलग्न)
- एजेन्डा: PMAY-G आवेदन सहायता, वृद्धभत्ता वितरण
- निर्णय: आवेदन क्याम्प 18 Sept; वितरण 22 Sept
- जिम्मेवारी: Kishan–सूचना; Anita–सूची जाँच; Dawa–स्थान व्यवस्थापन
- म्याद: 17–22 Sept

Output (Formal excerpt):
कार्यवृत्त: वार्ड 2 सभा (15 Sept 2025, 11 बजे, वार्ड भवन) ... निर्णयहरू: (1) PMAY-G आवेदन सहायता क्याम्प 18 Sept। (2) वृद्धभत्ता वितरण 22 Sept। जिम्मेवारी/म्याद: Kishan–सूचना (17 Sept), Anita–सूची जाँच (17 Sept), Dawa–स्थान (17 Sept) ...

### Example 3 — /report_bdo_weekly
Input counts:
- अवधि: 08–14 Sept 2025
- Schemes: PMAY-G (12 new), PDS (32 verified), Old-age pension (9 processed)
- Grievances: 7 total; 4 solved; 3 in-progress
- Notes: Ward 4 internet outage, need BDO coordination

Output (summary excerpt):
**Table**
| Scheme | New | Verified/Processed |
|---|---:|---:|
| PMAY-G | 12 | — |
| PDS | — | 32 |
| OAP | — | 9 |

**Key actions:** क्याम्प वार्ड 3 (18 Sept); वितरण 22 Sept।  
**Coordination needed:** Ward 4 net समस्या — BDO साहेबको सहयोग आवश्यक।
