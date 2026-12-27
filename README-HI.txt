BRAIN MASTER – MIND GYM
Created & developed by RN

यह पैकेज आपकी Brain Master गेम वेबसाइट/PWA के लिए है। इसमें मुख्य गेम फाइल index.html, offline cache के लिए sw.js और यह निर्देश फाइल शामिल हैं।

मुख्य विशेषताएँ
- कुल 13 गेम: 8 Brain Training गेम और 5 Brain Adventure गेम।
- Training गेम में Beginner, Intermediate और Advanced स्तर।
- Daily workout, daily puzzle, rewards, XP, coins, badges और streaks।
- Progress और settings इसी browser/device में सेव होते हैं।
- About स्क्रीन और RN creator branding जोड़ी गई है।

GitHub Pages पर अपडेट करने का तरीका
1. अपने GitHub repository में जाएँ।
2. पुरानी index.html और sw.js का backup रखें।
3. नई index.html और sw.js को repository के root में upload करके पुरानी files replace करें।
4. README-HI.txt को README.md नाम से upload कर सकते हैं, या इसे Hindi instructions के रूप में अलग रख सकते हैं।
5. सुनिश्चित करें कि repository के root में manifest.webmanifest, icon-192.svg और icon-512.svg भी मौजूद हों। ये तीन फाइलें इस अपडेट में शामिल नहीं हैं; अपने मौजूदा project से इन्हें हटाएँ नहीं।
6. GitHub Pages deployment पूरा होने के बाद website खोलें। पुराने cache के कारण तुरंत बदलाव न दिखे तो browser में page reload करें या site data/cache refresh करें।

महत्वपूर्ण
- यह browser/PWA वेबसाइट है, अपने-आप Play Store app नहीं बनती।
- Public GitHub Pages link से लोग browser में गेम खेल सकते हैं।
- Play Store के लिए अलग Android/Capacitor build, device testing, privacy policy और Play Console प्रक्रिया आवश्यक है।
- यह update source code और branding सुधारता है; सभी 13 games का पूर्ण device QA नहीं किया गया है।
- Progress browser के local storage में रहता है। Browser data साफ करने पर progress मिट सकता है।

© 2026 RN. All rights reserved.
