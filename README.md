# Hi, I'm Josephat

I am a fourth-year M.Sc. student in Computer Science and Engineering (Civilingenjör) at Umeå University. I build practical software for real problems and optimize it until it is fast and usable.

### Projects

- **[WarRoom-Net](https://github.com/JophX/warroom-net)**: a distributed reinforcement-learning agent for *Command & Conquer: Generals Zero Hour*. Trained from pro replays and with IMPALA/V-trace on one 8 GB GPU over 230,000+ games (~130,000/week), streamed across four shared Linux servers with a BBR-style capacity scheduler. Win rate against the no-cheat Hard AI went from 37% to 99% (115–1), from 3% to 42.5% against the cheating Hard AI, and to 86–93% against custom counter-bots. *(Python, PyTorch, CUDA, C++, Linux)*
- **[StudyFlow](https://github.com/JophX/studyflow)**: an adaptive study planner I use every day. A pure-function scheduling engine fits study blocks around lectures, sleep, exam crunch windows and energy caps, checked by a simulation harness with ten invariants plus idempotence. Cut the heaviest screen from 21 s to ~2 s on a ~3 s/call platform. *(TypeScript, React 19, Google Apps Script)*
- **[LearnHarness: StudyFlow edition](https://github.com/JophX/learnharness-studyflow)**: my fork of [Amos Blomqvist's LearnHarness](https://github.com/amosblomqvist/learnharness), turned into the app where I study my courses: course setup with a knowledge probe, a planner/teacher split, two-way StudyFlow sync through a durable outbox, and an append-only API spend guard. *(TypeScript, Next.js 16, React 19)*
- **[Macro Recorder](https://github.com/JophX/macro-recorder)**: a free Windows desktop automation tool with a UI for non-programmers: record, edit as a readable script, screen vision (OpenCV template matching, pixel search, OCR), step debugging and mouse-path smoothing. *(Python, PySide6/Qt 6, OpenCV, Tesseract)*

Contact: [josephatmugisha7@gmail.com](mailto:josephatmugisha7@gmail.com)
