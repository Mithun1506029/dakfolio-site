# Dakfolio - Google Play publish checklist (not part of the website)

## 1. Website (GitHub Pages)
1. GitHub par naya PUBLIC repo banao: `dakfolio-site`
2. Is folder ki saari files (index.html, style.css, 6 pages) repo me upload karo.
3. Repo > Settings > Pages > Branch: main, folder: / (root) > Save.
4. Kuch minute baad link: https://mithun1506029.github.io/dakfolio-site/
   - Privacy Policy URL (Play Console me yahi dena):
     https://mithun1506029.github.io/dakfolio-site/privacy-policy.html
   - Data deletion URL: .../data-deletion.html
5. Browser me har page khol kar check karo.

## 2. Play Console - App content
- Privacy policy: upar wala URL
- Ads: No
- App access: koi login nahi - "All functionality available without special access"
- Target audience: 18+
- Content rating questionnaire: koi violence/sexual content nahi
- Data safety:
  - Data collected: No (app data phone par hi rehta hai, server par nahi jaata)
  - Data shared: No
  - Security: data encrypted in transit = Yes (sirf HTTPS rate file), deletion request: app me account nahi
  - (Final answers Play Console ke form ke hisaab se khud confirm karna)
- Government apps declaration: "Independent app, not government" - sahi option chuno
- Financial features declaration: app loan/payment nahi deta - calculators/information only
- Permissions: sirf Notifications

## 3. Store listing (tumhe dena hai)
- App name: Dakfolio (max 30)
- Short description (max 80): PLI, RPLI & Post Office scheme calculators, customers and reminders.
- Full description: neeche
- Icon 512x512, Feature graphic 1024x500, phone screenshots (min 2) - India Post logo/emblem NA lagana
- Category: Finance (ya Tools); Contact email: mithundigitalworks@gmail.com

### Full description (draft)
Dakfolio helps you calculate, compare and manage PLI / RPLI premiums and Post Office savings schemes - offline, on your phone.

* PLI and RPLI premium, maturity and bonus calculator
* SB, RD, TD, MIS, SCSS, PPF, SSA, NSC and KVP calculators
* Customers, family and policies with reminders (Agent Mode)
* Postal Staff Tools for BPM, ABPM and staff: commission and incentive tools, bill forms, office calendar, quick utilities
* Document Studio: scan, edit and create PDFs on your phone
* No login. Your data stays on your phone.

Dakfolio is an independent app. It is not made by or connected to India Post, the Department of Posts or the Government of India. Results are estimates for guidance; please confirm rates and rules with the Post Office.

## 4. Release
- Signed App Bundle (.aab) banana hai: `flutter build appbundle --release` (keystore tumhare paas, password kisi ko mat dena)
- Play App Signing on rakho
- Naye personal developer account par pehle Closed testing (kam se kam 12 testers, 14 din) zaroori ho sakta hai - Play Console me dekh lena
- Publish ke baad `AppLinks.playStore` me link daalna hai (mai kar dunga)
