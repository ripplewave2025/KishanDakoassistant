# Slash Commands (Prompts)

## /notice
Fields: योजना_नाम, योग्यता, कागजात_सूची, अन्तिम_मिति, सम्पर्क_व्यक्ति/कार्यालय, वार्ड, स्थान (यदि छ)
Return: Formal notice, simple notice, SMS (160 char).

## /sms
Fields: नाम, योजना_नाम, कागजात, मिति_समय, सम्पर्क
Return: SMS-ready text.

## /minutes
Fields: मिति, समय, स्थान, उपस्थित (सूची), एजेन्डा (बुँदा), निर्णय (बुँदा), जिम्मेवारी(व्यक्ति→काम), म्याद
Return: Formal minutes + Simple summary + SMS recap.

## /grievance
Fields: टिकट_नम्बर, नाम, बिषय, अर्को_कदम, कार्यालय सम्पर्क
Return: Receipt (formal), Simple, SMS.

## /distribution
Fields: योजना_नाम, मिति, समय, स्थान, कागजात (लिन ल्याउनु पर्ने), सम्पर्क
Return: Notice (formal), Simple, SMS.

## /letter_bdo
Fields: ब्लक, विषय, संक्षिप्त_विवरण (१–२ अनुच्छेद), अनुरोध/आधार (बुँदा), संलग्न (सूची), प्रेषक_नाम, पद, ग्रामपंचायत
Return: Official letter format in Nepali.

## /brief_dm
Fields: महिना/अवधि, स्किम-wise प्रगति (तालिका/बुँदा), लाभार्थी संख्या (SC/ST/OBC/General), वितरण/भुक्तानी स्थिति, गुनासो/समाधान, अवरोध, आवश्यक निर्देशन/स्वीकृति
Return: 2–3 page brief (structured).

## /report_bdo_weekly
Fields: अवधि(मिति–मिति), ward-wise counts, schemes summary, grievances summary
Return: One-page weekly report with a small table + key actions + requests.

## /report_dm_monthly
Fields: महिना, प्रमुख उपलब्धि, स्किम x वार्ड सारांश, वितरण/भुक्तानी तालिका, समावेशीकरण सार, प्रमुख गुनासो, आवश्यक निर्देशन
Return: 2–3 page monthly brief.
