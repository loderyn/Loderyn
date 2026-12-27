# Loderyn Privacy Policy and Terms of Use

Last updated: 27 December 2026

This document explains what information the Loderyn desktop app keeps and where, when information leaves your computer, and for each case the purpose, the legal basis, the recipient and your rights. Reading this document does not mean you give explicit consent to anything. Where explicit consent is needed, it is asked separately from this document, right before you use the feature concerned. The [Turkish version](GIZLILIK.md) is the original; if the two versions differ, the Turkish version applies.

## 1. In short

- Loderyn doesn't ask you to create an account. It never asks for your name, email or a password.
- Loderyn has no server of its own. What you enter is kept in the app's local database on your computer, and the developer has no access to it.
- Loderyn shows no ads and collects no tracking, analytics or usage statistics.
- Information leaves your computer only when you use the AI features (4.1) or send anonymous feedback made up of ready-made options (4.2). You start these transfers yourself.
- Separately, Microsoft processes the data it collects itself through the Store and Windows under its own rules (4.3).
- If you open Loderyn's page on GitHub, GitHub processes information such as your IP address under its own rules (section 11).
- If you write to Loderyn on social media, the developer sees your message and username (section 13).

## 2. Contact

Loderyn is made by an independent developer. Loderyn has no support email, and the developer doesn't correspond with users by email. You can report problems and ideas by ticking ready-made options in the "Send feedback" window inside the app; no personal information is sent there.

## 3. Information kept on your computer

Everything you enter in the app is stored in a local SQLite database in the "Loderyn Verileri" folder on your computer:

- Courses, topics, exams, study plans and focus time
- Tasks on your to-do board and your habit tracking
- The reminders you set. When it is time, Loderyn opens a window on your screen and writes the reminder's name to the Windows notification center. This happens on your computer; Loderyn doesn't send your reminders anywhere.
- The instructor, class times, room and credits you enter for your courses
- Your absence records, exam grades, letter grades and the grade average calculated from them
- Notes, cards, question logs, concepts and the words you add to your dictionary
- Highlights and notes in PDFs
- Copies of the files you add to the Library, and their small previews
- Settings and automatic backups
- A copy of each piece of feedback you send
- Copies of the AI's answers (so the same request isn't sent again for the same document)
- The Google Gemini key you paste in for the AI features. This key is encrypted with Windows' own encryption system (DPAPI) and can only be decrypted by your Windows account.

This information is not sent to the developer or to third parties unless you choose specific content in an AI feature and start sending it. The app processes it only on your computer, for your own use, and it stays there until you delete it. You can delete all of it (including backups and AI answer copies) with Settings, Data and backup, Delete all my data. Other people who can access your Windows account can also see this folder.

## 4. Information that leaves your computer

### 4.1. AI features (Google Gemini)

AI features are optional and off by default. To turn them on, you enter the Gemini key you got from your own Google account and give permission in a separate window. If you don't turn them on, the rest of the app works the same.

**How does it work?** You use Gemini with your own key, through your own Google account. Loderyn is only the tool on your computer: it sends the content you choose straight from your computer to Google and shows you the answer. The content doesn't pass through the developer or any Loderyn server. The developer can't see what you send, what you ask, what answer you get, or your key.

**What is sent, and when?** Content is sent only when you use an AI feature:

- **Summaries, practice quizzes and card generation:** the text of the document you chose. If the document is scanned or its text can't be read, the PDF file itself. If a quiz is cut off, the questions prepared so far are also sent when the remaining ones are requested.
- **Asking a document questions:** the document's text or PDF, your question, and the last 4 questions and answers from the same conversation.
- **3 questions about a section you read:** the pages of the section you read in your exam plan, as a PDF. If the section is very large, only some of its pages. Your answers and your result are not sent; they stay on your computer.
- **Extracting concepts:** the content of the pages you chose.
- **Word meanings:** the word you look up and, if there is one, the sentence it appears in.
- **With every request:** your Gemini key and a ready-made instruction describing the task. Because of how internet connections work, Google also sees your IP address.
- **When testing the key and choosing a model:** only your key is sent; no document is sent.

Word and PowerPoint files are converted to PDF on your computer before they are sent. Your other notes, courses, exams, reminders, study times and the files you didn't choose are not sent.

**Purpose:** to produce the summary, quiz, card, concept or answer you asked for.

**Recipient:** Google (Gemini API). Google processes this content under its own terms: the Google APIs Terms of Service, the Gemini API Additional Terms of Service and the Google Privacy Policy.

**How does Google use the content?** This depends on whether your Google account is on the free or the paid service:

- **On the free service,** Google may use the content you send and the answers to develop its products and AI technologies. People may read and review the content. Google states that it disconnects the content from your account and key before review. Google asks you not to submit sensitive, confidential or personal information on the free service.
- **On the paid service,** Google states that it doesn't use the content to improve its products. It may keep the content for a limited time to prevent abuse.

This information is based on Google's terms dated 23 March 2026. Google may change its terms; Google's current text is the one that applies.

**Transfer abroad and its risks:** the content is processed on Google's servers outside Türkiye. The main risks are:

- The content may be processed in a country that doesn't protect personal data at the same level as Türkiye.
- It may be harder to use your rights or apply to an authority in that country.
- On the free service, the content may be read by people and used for product development.
- The developer can't take back or delete content that has reached Google.

**Legal basis:** the developer doesn't receive or store this content. To the extent the developer is considered responsible for this transfer, it is based on the explicit consent you give separately after the risks above have been explained to you (KVKK Art. 5(1) and Art. 9(6)(a)).

**What shouldn't you send?** Don't send the AI personal information such as your name, ID or student number or health information, other people's personal information, or confidential documents. If a document contains such information, remove it first.

**Permission and age:** the first time you turn on AI, you're asked to confirm that you are at least 18 and to give explicit consent. The boxes start unticked. Under Google's rules, people under 18 can't use these features.

**Europe and the United Kingdom:** under Google's rules, users in the European Economic Area, Switzerland and the United Kingdom may use only the paid Gemini service.

**What stays on your computer:** so that the same request isn't sent again, a copy of the summaries, quizzes, cards and concepts is kept on your computer. You can delete them with Settings, Data and backup, Delete all my data. Your key is stored encrypted with Windows' own encryption system (DPAPI).

**If you change your mind:** you can withdraw your permission at any time under Settings, AI, Withdraw permission. Your key is deleted from your computer and nothing new is sent to Google. This doesn't affect what was sent before you withdrew. For requests about content held by Google, you can contact Google directly, and you can also delete your key in Google AI Studio.

### 4.2. Anonymous feedback

The "Send feedback" window has no place to write; you only tick ready-made options. When you press Send, only the following is sent:

- The ready-made options you ticked (for example "PDF reader: It stutters while scrolling")
- The Loderyn version. If "Include system info" is on, also the Windows version, language and theme

No name, email address, free text, file, error text, device number or code specific to you is sent. Messages containing anything other than the ready-made options are also rejected on the developer's side. This is why the developer can't know who a piece of feedback came from and can't reply to you.

If an error occurs in Loderyn, its details are written only to the "hata.log" file on your computer and are not sent anywhere.

- **Purpose:** to find and fix bugs and improve the app.
- **Recipient and transfer:** your options are delivered through a Google Apps Script to a separate Gmail account that the developer uses for support, and stored on Google's servers outside Türkiye. As with any internet connection, Google can technically see your IP address while sending; this is not passed on to the developer.
- **Retention:** feedback is moved to the trash automatically 90 days after it was sent, and Gmail deletes it permanently within 30 days at the latest.

No feedback is ever sent unless you press Send. If there is no internet when you press it, your feedback is kept on your computer and sent automatically later.

### 4.3. Microsoft Store and Windows

When you download Loderyn from the Microsoft Store, the download and installation statistics are kept by Microsoft, not by Loderyn. Microsoft shows them to the developer in Partner Center as aggregate numbers: for example, how many times the app was downloaded, and from which countries and Windows versions. Depending on your Windows diagnostic data settings, Microsoft may also collect technical reports when the app crashes or stops responding, and show them to the developer.

This data is collected by Microsoft, not by the developer, and Microsoft processes it for its own purposes under the Microsoft Privacy Statement. What the developer sees are aggregate statistics, from which the developer can't identify you on their own. Ratings and reviews you write in the Store are shown publicly in the Store. You can choose how much diagnostic data Windows sends to Microsoft in Settings > Privacy & security > Diagnostics & feedback.

## 5. Sharing information

Loderyn does not sell or rent your information or use it for ads. Feedback that reaches the developer is kept only on the Google (Gmail) infrastructure described in 4.2, and is not shared with anyone else. AI content goes directly to Google as described in 4.1. Data that Microsoft collects itself is described in 4.3. If there is a court order or a lawful request from a competent public authority, only the requested information is shared, only with that authority and only to meet that legal obligation.

## 6. Your rights

Under Article 11 of the KVKK, you have the right to:

- learn whether your personal data is processed
- request information about it if it is
- learn the purpose of processing and whether it is used for that purpose
- know the third parties in Türkiye or abroad it has been transferred to
- ask for it to be corrected if it is incomplete or wrong
- ask for it to be deleted or destroyed under Article 7 of the KVKK
- ask for corrections and deletions to be notified to the third parties it was transferred to
- object to a result against you that comes solely from automated analysis of the processed data
- claim compensation if you suffer damage from unlawful processing

Loderyn makes no automated decisions about you. The AI features only produce content about the document you choose. Because the app sends no personal data to the developer, the developer holds no record known to be yours that could be corrected or deleted.

How to use your rights:

- You can delete all Loderyn data on your computer at any time: Settings, Data and backup, Delete all my data. This cannot be undone, and it doesn't touch your own files in your course folders.
- You can withdraw your explicit consent for AI at any time: Settings, AI, Withdraw permission.
- Because feedback contains nothing that can be linked to you, it isn't possible to find which feedback is yours; all of it is deleted automatically after 90 days.
- Your right to use the application and complaint methods provided by the KVKK is reserved.
- AI content sent directly to Google is not held by the developer. For requests about it, use Google's own tools or contact Google directly.

If you live outside Türkiye, the data protection law where you live (for example the GDPR in the European Union and the United Kingdom) may give you the right to access, correct, delete, restrict or move your data, to object to its processing, to withdraw consent you have given and to complain to the data protection authority in your country. What you enter in the app stays on your own computer, so you can view, correct, back up and delete it inside the app.

## 7. Children

Because of Google's rules, Loderyn's AI features are not suitable for people under 18; if you are under 18, don't use them. The rest of the app runs on your computer and sends no personal data to the developer. If you are under 18, make requests about your personal data through your parent or legal guardian where possible.

## 8. Security

Your data stays on your computer, protected by your Windows account. The Gemini key is stored encrypted. AI and feedback connections are encrypted (HTTPS). Keeping your computer secure (Windows password, updates, virus protection) is your responsibility.

## 9. Changes

If this document changes, the date at the top is updated and the next time you open Loderyn it shows the new version. If explicit consent is needed for new or changed processing, it is asked separately from this document, before you use that feature. The current version is always available under Settings, Shortcuts and about, and on Loderyn's GitHub page.

## 10. Terms of use

- These terms of use are separate from the explicit consents under the KVKK. Accepting the terms does not mean you consent to the AI features.
- Loderyn is provided free of charge. It is not guaranteed to work without interruptions or errors, and the accuracy of AI output is not guaranteed. Back up your important data regularly. Reminders appear only while Loderyn is open; don't rely on them alone for things you can't afford to miss.
- These provisions do not remove consumer rights that cannot be limited under mandatory law, or the developer's liability arising from law.
- Summaries, questions, cards and word information generated by AI may be wrong or incomplete. Check them against the original source.
- AI features run on your own Google account and key. If your key is on the free tier ("Free tier"), Google doesn't charge you. If you turned on billing in your Google account ("Set up billing"), Google may charge you for your use. Those charges are between you and Google, and it's your responsibility to keep track of your key's billing status and your spending. Loderyn doesn't pay or refund them and can't see whether your account is on a paid plan.
- The copyright in files you add to Loderyn belongs to their owners. Loderyn shows these files only on your computer and shares them with no one. It's your responsibility to make sure you are entitled to use the files and that you follow the rules of your school or workplace and of the file's owner. This includes sending them to the AI.
- You may not use Loderyn for any unlawful purpose.
- The open source libraries used in Loderyn and their licenses are listed in the app under Settings, Shortcuts and about, Credits and licenses.

## 11. Loderyn's GitHub page

This section is about Loderyn's page on github.com, not the app.

The page is on GitHub's own website and is run by GitHub, Inc. When you open it, GitHub receives technical information such as your IP address and browser details, may process it on servers outside Türkiye and may use cookies. The [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) applies.

The developer doesn't see or record your IP address. GitHub shows the developer only aggregate numbers, such as how many times the page was opened and which sites visitors came from. The developer adds no forms, counters or tracking tools to the page.

## 12. loderyn.com

The loderyn.com introduction page is published through Cloudflare. When you open it, Cloudflare processes technical information such as your IP address so that it can show you the page. We don't record this information; the page has no cookies, forms or visitor counter.

## 13. Social media and the test group

Loderyn has accounts on Instagram, TikTok and X. When you visit those sites, each platform processes your information under its own rules. If you send Loderyn a message or write a comment, the developer sees your username and what you wrote. It is used only to answer you and to solve the problem you describe; it is not matched with data in the app and is not sold to anyone. You can delete what you wrote on that platform. Don't share personal or confidential information in your message.

If you gave the email address of your Microsoft account to try the app before it was open to everyone, the address was added to a test list in Microsoft Partner Center only so that you could download the app. To have it removed from the list, write to the same place where you gave it.
