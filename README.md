![Shenouda Emad](hero.png)

# شنودة عماد

ببني أدوات برمجية بتنافس أدوات الناس بتعتمد عليها فعلًا — بعضها مقفول المصدر وبعضها مفتوح — وكل أداة معاها سكربت تحقق بيقارن نتايجها بأداة مرجعية وبيقيس الفرق. من الإسكندرية، مصر.

## أقوى ٦ مشاريع

### مِرْصاد · mirsad
بديل مفتوح لـ Process Explorer بتاعة Sysinternals على لينكس: شجرة عمليات لايف، وكل file descriptor وsocket لكل عملية.

<img width="760" src="https://raw.githubusercontent.com/shenoudaemad/mirsad/main/assets/mirsad-tree.png" alt="mirsad live process tree">

[الريبو](https://github.com/shenoudaemad/mirsad) · [الإصدار](https://github.com/shenoudaemad/mirsad/releases/tag/v1.0.0)

### سِجِل · sijil
قارئ سجلات أحداث ويندوز (`.evtx`) بيشتغل على أي نظام: EventID وChannel وProvider وEventData بقيمهم، من غير ويندوز ومن غير تسجيل.

<img width="760" src="https://raw.githubusercontent.com/shenoudaemad/sijil/main/assets/sijil-report-top.png" alt="sijil report with event fields">

[الريبو](https://github.com/shenoudaemad/sijil) · [الإصدار](https://github.com/shenoudaemad/sijil/releases/tag/v1.1.0)

### barq
بحث فوري في أسماء الملفات: فهرس مضغوط، سطر أوامر وواجهة ويب محلية. ٢٠٠ ألف ملف اتفحصوا واتفهرسوا في ٠.٣٥ ثانية، والبحث ٠.١٤ مللي ثانية.

<img width="760" src="https://raw.githubusercontent.com/shenoudaemad/barq/main/assets/barq-ui.png" alt="barq web UI with search results">

[الريبو](https://github.com/shenoudaemad/barq) · [الإصدار](https://github.com/shenoudaemad/barq/releases/tag/v0.1.0)

### سَنَد · sanad
بديل GNU Make (أداة مفتوحة المصدر ومعروفة، GPLv3) بيقرر إعادة البناء من hash المحتوى مش من التواريخ: بيقرا نفس الـMakefile، و`touch` مش بيعمل حاجة.

<img width="760" src="https://raw.githubusercontent.com/shenoudaemad/sanad/main/screenshots/04b-sanad-parallel.png" alt="sanad parallel build output">

[الريبو](https://github.com/shenoudaemad/sanad) · [الإصدار](https://github.com/shenoudaemad/sanad/releases)

### Updraft
وكيل صوتي بيفهم عربي وإنجليزي، بيشتغل على ويندوز وأندرويد من عقل واحد على الجهاز — من غير موديل ولا مفتاح API ولا تتبّع.

<img width="760" src="https://raw.githubusercontent.com/shenoudaemad/updraft/main/assets/updraft-plan.png" alt="updraft Arabic command and plan">

[الريبو](https://github.com/shenoudaemad/updraft)

### nvscope
فهرس مستقل لدعم كروت الشاشة في درايفرات NVIDIA: أنهي إصدار بيدعم أنهي كارت، وإمتى الكارت خرج من الدعم. بيقرا حزم NVIDIA الرسمية نفسها.

<img width="760" src="https://raw.githubusercontent.com/shenoudaemad/nvscope/main/assets/nvscope-cli.png" alt="nvscope CLI showing a card losing support">

[الريبو](https://github.com/shenoudaemad/nvscope) · [الإصدار](https://github.com/shenoudaemad/nvscope/releases)

## مين اللي بنافسه بالظبط

Process Explorer وEvent Viewer وEverything أدوات **مقفولة المصدر**. GNU Make **مفتوح المصدر** (GPLv3) وده مكتوب في README بتاع sanad نفسه — الميزة هناك إن القرار بالـhash مش بالتاريخ، مش إن الأداة التانية مقفولة. nvscope مش بديل لبرنامج: هو بيوفر البحث اليدوي في ملاحظات إصدارات درايفرات NVIDIA. Updraft بيقف ضد Windows Voice Access.

## إزاي بتتأكد إن الأرقام صح

كل أداة فوق معاها سكربت تحقق (`verify.py` أو نظيره) بيشغّل الأداء الحقيقية جنب أداة مرجعية في نفس اللحظة، وبيطبع الرقمين مع بعض ويسجّل الفرق. وكل README فيه قسم «الحدود الصادقة» بيقول بالظبط إيه اللي مش شغال وإيه اللي اتجرّب على كام ملف.

## مشاريع تعلّم من الصفر

خوارزميات مكتوبة بـ NumPy من غير مكتبات جاهزة، ومقارنة بنتائج المكتبات المعروفة:

[K-means](https://github.com/shenoudaemad/kmeans-image-lab) · [شجرة قرار وغابة عشوائية](https://github.com/shenoudaemad/random-forest-scratch) · [Naive Bayes وTF-IDF](https://github.com/shenoudaemad/news-nlp-classifier) · [Holt-Winters وكشف الشذوذ](https://github.com/shenoudaemad/time-series-lab) · [Eigenfaces](https://github.com/shenoudaemad/eigenfaces-recognition) · [توصية بالأفلام](https://github.com/shenoudaemad/movielens-recommender) · [CNN على MNIST](https://github.com/shenoudaemad/mnist-cnn-numpy) · [YOLOv8n ONNX من غير ultralytics](https://github.com/shenoudaemad/yolov8n-onnx-detector) · [كشف حارات الطريق](https://github.com/shenoudaemad/lane-detection-cv) · [Q-learning على Snake](https://github.com/shenoudaemad/snake-qlearning)

## مشاريع بيانات مفتوحة

[مَزلقان](https://github.com/shenoudaemad/mazleqan) — حصر مزلقانات السكة الحديد في مصر من خرائط مفتوحة · [مُدرِك](https://modrek.pages.dev) — مساعد ذكاء اصطناعي بيتكلم مصري

---

# Shenouda Emad (English)

I build software tools that compete with tools people already rely on - some closed source, some open. Every tool ships with a verification script that runs it next to a reference tool and prints the difference. Based in Alexandria, Egypt.

## Six strongest projects

**mirsad** - an open replacement for Sysinternals Process Explorer on Linux: a live process tree, and every file descriptor and socket each process holds. [repo](https://github.com/shenoudaemad/mirsad) · [release](https://github.com/shenoudaemad/mirsad/releases/tag/v1.0.0)

**sijil** - a reader for Windows event logs (`.evtx`) that runs anywhere: EventID, Channel, Provider and EventData with their real values, no Windows, no sign-in. [repo](https://github.com/shenoudaemad/sijil) · [release](https://github.com/shenoudaemad/sijil/releases/tag/v1.1.0)

**barq** - instant file-name search: one compressed index, a CLI and a local web UI. 200,000 files indexed in 0.35 s, a search answered in 0.14 ms. [repo](https://github.com/shenoudaemad/barq) · [release](https://github.com/shenoudaemad/barq/releases/tag/v0.1.0)

**sanad** - a drop-in replacement for GNU Make (open source, GPLv3, and the README says so) that decides what to rebuild from content hashes instead of timestamps. It reads your existing Makefile; `touch` does nothing. [repo](https://github.com/shenoudaemad/sanad) · [release](https://github.com/shenoudaemad/sanad/releases)

**Updraft** - a voice agent that understands Arabic and English, running on Windows and Android from one on-device brain: no model, no API key, no telemetry. [repo](https://github.com/shenoudaemad/updraft)

**nvscope** - an independent support index for NVIDIA drivers: which releases support which GPU, and when a card lost support. It reads the official NVIDIA driver packages themselves. [repo](https://github.com/shenoudaemad/nvscope) · [release](https://github.com/shenoudaemad/nvscope/releases)

## Who each tool is measured against

Process Explorer, Event Viewer and Everything are **closed source**. GNU Make is **open source** (GPLv3) and sanad's README says so - the advantage there is hash-based rebuild decisions, not the other tool's licence. nvscope is not a replacement for a program: it saves the manual search through NVIDIA driver release notes. Updraft stands against Windows Voice Access.

## How the numbers are checked

Every tool above ships a verification script that runs it next to a reference tool in the same moment, prints both numbers, and records the difference. Every README has an "honest limits" section that says exactly what does not work and how many files were tested.

## Built from scratch

Algorithms written in plain NumPy, benchmarked against the established libraries:

[K-means](https://github.com/shenoudaemad/kmeans-image-lab) · [decision trees and random forest](https://github.com/shenoudaemad/random-forest-scratch) · [Naive Bayes and TF-IDF](https://github.com/shenoudaemad/news-nlp-classifier) · [Holt-Winters and anomaly detection](https://github.com/shenoudaemad/time-series-lab) · [eigenfaces](https://github.com/shenoudaemad/eigenfaces-recognition) · [movie recommender](https://github.com/shenoudaemad/movielens-recommender) · [CNN on MNIST](https://github.com/shenoudaemad/mnist-cnn-numpy) · [YOLOv8n ONNX without ultralytics](https://github.com/shenoudaemad/yolov8n-onnx-detector) · [lane detection](https://github.com/shenoudaemad/lane-detection-cv) · [Q-learning on Snake](https://github.com/shenoudaemad/snake-qlearning)

## Open data

[Mazleqan](https://github.com/shenoudaemad/mazleqan) - Egypt's railway level crossings, rebuilt from open map data · [Modrek](https://modrek.pages.dev) - an Arabic-first AI assistant
