# مختبر جدولة المعالج | CPU Scheduling Lab

![CPU Scheduling Lab](assets/banner.svg)

[![Live Demo](https://img.shields.io/badge/Live-Demo-22d3ee?style=for-the-badge)](https://murtaza-omr.github.io/cpu-scheduling-lab/) [![Stars](https://img.shields.io/github/stars/Murtaza-omr/cpu-scheduling-lab?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/cpu-scheduling-lab)

**المبرمج مرتضى | Programmer Mortada**

🔴 **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/cpu-scheduling-lab/

## العربية

مختبر جدولة معالج حقيقي يعمل بالكامل في المتصفح: أدخل عملياتك (زمن وصول وانفجار Burst وأولوية)، فيحسب سبع خوارزميات جدولة بدقة ويرسم مخطط Gantt متحركاً ولوحة تحكم ومقارنة عادلة على نفس البيانات. مختبرات جدولة أنظمة التشغيل منتشرة في جامعات وشركات أمريكا وأوروبا ونادرة بالعربية في الشرق الأوسط.

### ما يحسبه فعلياً
- **سبع خوارزميات**: FCFS، SJF بلا مقاطعة، SRTF، أولوية بلا مقاطعة، أولوية بمقاطعة، Round Robin، وMLFQ بثلاثة مستويات (Q ثم 2Q ثم FCFS).
- **ضبط حقيقي**: كمّ الزمن Quantum، كلفة تبديل السياق (تُدخل كقطعة CS في المخطط وتدخل في الانتظار)، تقادم الأولوية Aging ضد التجويع، وتعزيز MLFQ الدوري Boost.
- **لوحة تحكم بارزة** بثمانية مؤشرات حية: متوسط الانتظار والإنجاز والاستجابة، الإنتاجية، استغلال المعالج، زمن الإنهاء الكلي، تبديلات السياق، أقصى بطء نسبي — مع رسم مقارنة الخوارزميات ورسم انتظار كل عملية وتنبيهات محسوبة (قافلة/تجويع/كلفة تبديل/خمول).
- **مخطط Gantt متحرك**: تشغيل وخطوة ومنزلق زمن، مع طابور الجاهزية الحقيقي عند كل لحظة.
- **مقارنة كاملة** للخوارزميات السبع على نفس العمليات مرتبة بمتوسط الانتظار مع الأفضل مظلَّلاً.
- **بياناتك أنت**: تحرير مباشر، أمثلة بداية (كتاب جامعي/قافلة/تفاعلي/تجويع)، استيراد CSV، تصدير نتائج CSV وسيناريو JSON، حفظ سيناريوهات في متصفحك.
- مساعد «صابونة AI» داخل المشروع يشرح ويقرأ بياناتك الحالية، والأسئلة العامة عبر خدمة صابونة — دون أي مفتاح API منك.

> صدق تقني: حساب جدولة دقيق بنموذج الكتب الجامعية (زمن صحيح، انفجار CPU واحد لكل عملية بلا حظر إدخال/إخراج، الأولوية الأصغر أهم، التعادل للوصول الأبكر، وفي Round Robin الواصل الجديد يدخل قبل منتهي الكمّ). ليس نواة نظام تشغيل حقيقية ولا يدّعي ذلك؛ الجداول الحقيقية تضيف أنوية متعددة وانفجارات مجهولة وتقارب كاش. بياناتك لا تغادر متصفحك.

### طريقة الاستخدام
1. عدّل العمليات في الجدول (وصول/انفجار/أولوية) أو استورد CSV بصيغة `name,arrival,burst,priority` أو اختر مثال بداية.
2. اختر الخوارزمية واضبط الكمّ وكلفة التبديل والتقادم والتعزيز.
3. اقرأ لوحة التحكم والرسوم والتنبيهات — كلها تتحدث فوراً.
4. شغّل مخطط Gantt أو حرّك المنزلق وراقب طابور الجاهزية لحظة بلحظة.
5. قارن الخوارزميات السبع في تبويب المقارنة، ثم صدّر النتائج أو احفظ السيناريو.

## English

A real CPU scheduling lab running fully in the browser: enter your processes (arrival, burst, priority) and it computes seven scheduling algorithms exactly, with an animated Gantt chart, a dashboard, and a fair comparison on the same data. OS scheduling labs are common in US/European universities and companies and rare in Arabic in the Middle East.

### What it really computes
- **Seven algorithms**: FCFS, non-preemptive SJF, SRTF, non-preemptive priority, preemptive priority, Round Robin, and 3-level MLFQ (Q, 2Q, then FCFS).
- **Real tuning**: time quantum, context-switch cost (inserted as CS segments in the Gantt and counted into waiting), priority aging against starvation, and periodic MLFQ boost.
- **Prominent dashboard** with eight live indicators: average waiting/turnaround/response, throughput, CPU utilization, makespan, context switches, max slowdown — plus algorithm-comparison and per-process waiting charts and computed warnings (convoy/starvation/switch cost/idle).
- **Animated Gantt chart**: play, step and time scrubber, with the real ready queue at every moment.
- **Full comparison** of all seven algorithms on the same processes, sorted by average waiting with best values highlighted.
- **Your own data**: direct editing, starter examples (textbook/convoy/interactive/starvation), CSV import, results CSV and scenario JSON export, scenarios saved in your browser.
- **Sabouna AI** assistant inside the project explains and reads your current data; general questions go through the Sabouna service — no API key from you.

> Technical honesty: exact textbook-model scheduling computation (integer time, one CPU burst per process with no I/O blocking, lower priority number is more important, ties to earlier arrival, and in Round Robin new arrivals join before the quantum-expired process). It is not a real OS kernel and does not claim to be; real schedulers add multiple cores, unknown bursts and cache affinity. Your data never leaves your browser.

### How to use
1. Edit processes in the table (arrival/burst/priority), import CSV as `name,arrival,burst,priority`, or pick a starter example.
2. Choose the algorithm and tune quantum, switch cost, aging and boost.
3. Read the dashboard, charts and warnings — all update instantly.
4. Play the Gantt chart or scrub time and watch the ready queue moment by moment.
5. Compare all seven algorithms in the comparison tab, then export results or save the scenario.

---

**المبرمج مرتضى | Programmer Mortada** · هندسة الكمبيوتر | Computer Engineering
