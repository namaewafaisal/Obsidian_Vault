# **Cross-platform desktop development: learning cost vs engineering benefits**

The comparison should not be simply "which framework is fastest?" The real question is:

**How much engineering effort does it take to build, maintain and distribute a good desktop application, and what do you get in return?**

I'll compare the major desktop application technologies across:

1. Learning effort — how difficult the language and framework are to learn.
2. Development effort — how much code and work are needed to implement features.
3. Maintainability — how difficult the application becomes to extend and maintain.
4. Runtime efficiency — CPU, RAM, startup and binary overhead.
5. Native integration — operating-system APIs, widgets, notifications, shortcuts, etc.
6. Cross-platform support — Windows, Linux, macOS and mobile.
7. Ecosystem maturity — libraries, documentation, community and long-term stability.

The scope is **desktop GUI application development**, including media players, editors, file managers, system utilities and productivity applications.

A qualification about the numbers: there is no reliable universal lines-of-code benchmark across these frameworks. A 500-line application can be harder to maintain than a 2,000-line application. I'll use relative engineering estimates for the same moderately complex application rather than inventing LOC or RAM measurements.

## **1. The complete technology landscape**

These are the major options worth considering. Each row represents a language/framework combination, not just a programming language.

### **A. Native and systems-oriented frameworks**

| Language + framework | Learning effort | Coding effort | Runtime efficiency  | Native integration | Cross-platform |
| -------------------- | --------------- | ------------- | ------------------- | ------------------ | -------------- |
| C + GTK4             | High            | High          | Excellent           | Excellent on Linux | Good           |
| C++ + Qt Widgets     | High            | Medium        | Excellent           | Excellent          | Excellent      |
| C++ + Qt Quick/QML   | Medium–high     | Low–medium    | Excellent           | Very good          | Excellent      |
| C++ + wxWidgets      | High            | Medium–high   | Excellent           | Excellent          | Excellent      |
| Rust + GPUI          | Very high       | Medium–high   | Excellent potential | Good, evolving     | Good           |
| Rust + Slint         | High            | Medium        | Excellent           | Good               | Excellent      |
| Rust + Iced          | Very high       | Medium–high   | Excellent potential | Moderate           | Good           |
| Rust + egui          | High            | Low–medium    | Excellent potential | Moderate           | Good           |
| Rust + GTK4 (gtk-rs) | Very high       | High          | Excellent           | Excellent on Linux | Good           |

Sources: [GTK language bindings](https://www.gtk.org/docs/language-bindings/?utm_source=chatgpt.com), [Qt documentation](https://doc.qt.io/qt-6/qt-intro.html?utm_source=chatgpt.com), [wxWidgets](https://wxwidgets.org/about/?utm_source=chatgpt.com), [GPUI](https://github.com/zed-industries/gpui?utm_source=chatgpt.com), [Slint](https://slint.dev/faqs?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.gtk.org\&sz=32)

The GTK Team+5



**Important distinctions:**

- Qt Widgets is a mature widget toolkit. Qt Quick is a declarative UI system with a different development model.
- GPUI gives you substantial control over custom interfaces, but you must account for its pre-1.0 API.
- Slint is particularly interesting because it separates UI declaration from application logic and supports both Rust and C++.
- GTK is especially compelling for Linux desktop integration.
- wxWidgets uses platform-native controls, which is useful when conventional desktop behaviour matters more than highly customised visuals.

### **B. Managed languages**

| Language + framework           | Learning effort | Coding effort | Runtime efficiency | Native integration   | Cross-platform       |
| ------------------------------ | --------------- | ------------- | ------------------ | -------------------- | -------------------- |
| C# + Avalonia                  | Medium          | Low–medium    | Very good          | Good                 | Excellent            |
| C# + .NET MAUI                 | Medium          | Medium        | Very good          | Good                 | Windows/macOS/mobile |
| C# + WPF                       | Low–medium      | Low           | Very good          | Excellent on Windows | Windows only         |
| Java + JavaFX                  | Medium          | Medium        | Good               | Good                 | Good                 |
| Kotlin + Compose Multiplatform | Medium–high     | Low–medium    | Very good          | Good                 | Excellent            |
| Python + PySide6               | Low–medium      | Low           | Good               | Excellent through Qt | Excellent            |
| Python + PyQt6                 | Low–medium      | Low           | Good               | Excellent through Qt | Excellent            |
| Python + Tkinter               | Low             | Low           | Good               | Basic                | Good                 |

Sources: [Avalonia](https://docs.avaloniaui.net/?utm_source=chatgpt.com), [.NET MAUI](https://learn.microsoft.com/dotnet/maui/?utm_source=chatgpt.com), [JavaFX](https://openjfx.io/?utm_source=chatgpt.com), [Compose Multiplatform](https://kotlinlang.org/docs/multiplatform/compose-compatibility-and-versioning.html?utm_source=chatgpt.com), [Qt for Python](https://doc.qt.io/qtforpython-6/?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.avaloniaui.net\&sz=32)

Avalonia Docs+3



A few things worth understanding:

- **Avalonia:** One of the strongest alternatives to Qt for cross-platform desktop applications. Uses its own rendering engine rather than simply wrapping native widgets.
- **JavaFX:** Mature enough for conventional desktop applications, particularly where Java expertise already exists.
- **Compose Multiplatform:** Attractive if you want to share Kotlin UI and business logic across desktop and mobile.
- **PySide6:** One of the fastest ways to build functional desktop utilities. Its runtime footprint is still based on Qt, not the lightweight Python interpreter alone.
- **WPF:** Excellent Windows technology, but not an appropriate choice for a Linux/macOS application.

### **C. Web-based and hybrid frameworks**

| Language + framework  | Learning effort | Coding effort | Runtime efficiency  | Native integration | Cross-platform |
| --------------------- | --------------- | ------------- | ------------------- | ------------------ | -------------- |
| TypeScript + Electron | Low–medium      | Low           | High overhead       | Good               | Excellent      |
| TypeScript + Tauri    | Medium          | Low–medium    | Low–medium overhead | Very good          | Excellent      |
| Go + Wails            | Low–medium      | Low–medium    | Low–medium overhead | Good               | Good           |
| Go + Fyne             | Low–medium      | Medium        | Good                | Moderate           | Good           |
| Rust + Dioxus         | High            | Low–medium    | Low–medium overhead | Good               | Excellent      |
| Rust + Tauri          | Medium–high     | Low–medium    | Low–medium overhead | Very good          | Excellent      |
| Dart + Flutter        | Medium          | Low–medium    | Medium              | Good               | Excellent      |

Sources: [Electron](https://www.electronjs.org/docs/latest?utm_source=chatgpt.com), [Tauri](https://v2.tauri.app/concept/architecture/?utm_source=chatgpt.com), [Wails](https://wails.io/concepts/architecture/?utm_source=chatgpt.com), [Flutter](https://docs.flutter.dev/?utm_source=chatgpt.com), [Dioxus](https://dioxuslabs.com/?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.electronjs.org\&sz=32)

Electron+4



The critical difference between these:

- Electron bundles Chromium and Node.js.
- Tauri uses the operating system's WebView.
- Wails uses Go for its backend and the operating system's WebView.
- Dioxus desktop also uses a system WebView.
- Flutter draws its own interface using its rendering engine.

Therefore, Tauri is not equivalent to GPUI, despite both using Rust.

Tauri still uses web technologies for the UI. GPUI uses Rust components and its own rendering system.

## **2. The actual learning and development curve**

The table above describes relative effort. This section explains *why* the effort differs.

Imagine building the same application in every framework:

- Sidebar navigation.
- Movie catalogue with posters.
- Search and filtering.
- Settings.
- Profiles.
- API integration.
- Background tasks.
- Video playback.
- Notifications and keyboard shortcuts.

We can divide the work into four stages.

**Development stages**

1. **Stage 1 — Basic interface**

   Window, layout, buttons, navigation, styling.
2. **Stage 2 — Application functionality**

   State management, databases, APIs, background work.
3. **Stage 3 — Desktop integration**

   Filesystem, notifications, shortcuts, system tray, media playback.
4. **Stage 4 — Production readiness**

   Packaging, updates, accessibility, testing, multiple operating systems and long-term maintenance.

Here is how the technologies behave across those stages.

| Technology            | Stage 1     | Stage 2     | Stage 3       | Stage 4 |
| --------------------- | ----------- | ----------- | ------------- | ------- |
| Electron              | Very easy   | Easy        | Easy          | Medium  |
| Tauri                 | Easy        | Medium      | Medium        | Medium  |
| Flutter               | Easy        | Easy        | Medium        | Medium  |
| Qt/QML                | Medium      | Medium      | Easy–medium   | Medium  |
| Qt Widgets            | Medium      | Medium      | Easy          | Medium  |
| Avalonia              | Easy        | Easy        | Medium        | Medium  |
| PySide6               | Very easy   | Easy        | Easy          | Medium  |
| GPUI                  | Medium–hard | Hard        | Hard          | Hard    |
| GTK/C                 | Hard        | Hard        | Easy on Linux | Hard    |
| Rust/GTK              | Hard        | Hard        | Medium        | Hard    |
| Slint                 | Medium      | Medium      | Medium        | Medium  |
| JavaFX                | Easy–medium | Easy–medium | Medium        | Medium  |
| Compose Multiplatform | Medium      | Medium      | Medium        | Medium  |
| C++/wxWidgets         | Medium–hard | Medium      | Easy–medium   | Medium  |

These are reasoned estimates, not published controlled measurements.

### **Why does GPUI have a higher development cost?**

Consider a basic settings page.

In a mature framework, you might have:

- A ready-made settings component.
- Form validation.
- Native file pickers.
- Theme support.
- Accessibility integration.

In GPUI, you may have to build or integrate more of these pieces.

The difficulty is not necessarily writing the initial interface. It is building all the supporting infrastructure that makes the interface a complete application.

This is why a framework's ecosystem is just as important as its rendering performance.

## **3. Learning effort versus long-term maintainability**

These are two different curves.

A framework can be difficult to learn but easy to maintain once you understand its architecture. Conversely, something easy to start with can become difficult when the project grows.

| Technology            | Initial learning | Large-project maintainability | Ecosystem maturity |
| --------------------- | ---------------- | ----------------------------- | ------------------ |
| Electron              | Easy             | Good                          | Very high          |
| Tauri                 | Medium           | Very good                     | High               |
| Flutter               | Medium           | Very good                     | High               |
| Qt/C++                | Hard             | Excellent                     | Very high          |
| Qt/QML                | Medium           | Very good                     | Very high          |
| GTK/C                 | Hard             | Good                          | High               |
| GPUI                  | Very hard        | Uncertain                     | Low–medium         |
| Slint                 | Medium           | Good                          | Medium             |
| Avalonia              | Medium           | Very good                     | High               |
| JavaFX                | Medium           | Good                          | High               |
| PySide6               | Easy             | Good                          | High               |
| Compose Multiplatform | Medium–hard      | Very good                     | Growing            |
| Go/Wails              | Easy–medium      | Good                          | Medium             |
| wxWidgets             | Hard             | Good                          | High               |

The GPUI maintainability rating is deliberately uncertain. Its Rust type system helps prevent entire categories of bugs, but its pre-1.0 API and smaller ecosystem increase maintenance risk.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **What actually determines maintainability?**

I would consider five factors:

1. **Language safety:** Does the language prevent memory errors and invalid states?
2. **Framework maturity:** Are APIs stable? Are there established patterns?
3. **Ecosystem:** Can you reuse existing libraries?
4. **Architecture:** Can the application be separated into independent modules?
5. **Portability:** How much platform-specific code must you maintain?

This is why Rust + GPUI isn't automatically more maintainable than C++ + Qt.

Rust provides strong memory-safety guarantees, but the framework's maturity and available libraries are separate questions.

## **4. Runtime efficiency: What do you actually get?**

We need to distinguish three things:

- Framework overhead.
- Application overhead.
- Operating-system and graphics-driver overhead.

A framework may have a relatively small runtime but an application that loads hundreds of images and maintains enormous caches.

Here is the architectural comparison.

| Technology            | UI rendering approach    | Runtime characteristics                                       |
| --------------------- | ------------------------ | ------------------------------------------------------------- |
| Electron              | Chromium/Blink           | Large browser runtime                                         |
| Tauri                 | System WebView           | Smaller application package; WebView still consumes resources |
| Wails                 | System WebView           | Small application package; Go backend                         |
| Flutter               | Own rendering engine     | Engine and rendering resources included                       |
| Qt Widgets            | Native Qt widget system  | Compiled native application                                   |
| Qt Quick              | Scene graph/GPU          | Compiled application plus Qt runtime                          |
| GTK                   | Native toolkit           | Compiled application plus GTK libraries                       |
| GPUI                  | Custom GPU-backed UI     | Native Rust application plus GPUI                             |
| Slint                 | Own UI rendering engine  | Compact deployment possible                                   |
| Avalonia              | Own rendering engine     | .NET runtime and rendering stack                              |
| JavaFX                | JavaFX graphics pipeline | JVM and JavaFX runtime                                        |
| PySide6               | Qt rendering             | Python plus Qt runtime                                        |
| Compose Multiplatform | Skia-based rendering     | Kotlin/JVM desktop runtime and rendering stack                |
| wxWidgets             | Platform-native widgets  | Compiled native application                                   |

A crucial correction to simplistic comparisons:

**A native executable does not mean all its dependencies are included in the executable.**

Qt, GTK, Slint, GPUI and other frameworks still have runtime dependencies, assets, graphics resources and shared libraries.

Likewise, Tauri's small installer doesn't guarantee that its running memory footprint will always be small. The system WebView still needs memory.

Tauri's architecture and Linux dependencies are documented here: [Tauri architecture](https://v2.tauri.app/concept/architecture/?utm_source=chatgpt.com) and [Platform prerequisites](https://v2.tauri.app/start/prerequisites/?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://v2.tauri.app\&sz=32)

Tauri+1



### **My relative efficiency assessment**

Expected potential for a reasonably optimised application, not measured benchmark rankings.

| Technology     | RAM overhead | CPU potential | GPU efficiency potential |
| -------------- | ------------ | ------------- | ------------------------ |
| C/GTK          | Very low     | Excellent     | Excellent                |
| C++/Qt Widgets | Low          | Excellent     | Very good                |
| C++/Qt Quick   | Low–medium   | Very good     | Excellent                |
| C++/wxWidgets  | Low          | Excellent     | Framework-dependent      |
| Rust/GPUI      | Low–medium   | Excellent     | Excellent                |
| Rust/Slint     | Low          | Excellent     | Excellent                |
| Rust/Iced      | Low–medium   | Very good     | Very good                |
| Rust/egui      | Low–medium   | Very good     | Very good                |
| Rust/Tauri     | Low–medium   | Good          | WebView-dependent        |
| C#/Avalonia    | Medium       | Very good     | Very good                |
| JavaFX         | Medium–high  | Good          | Good                     |
| Python/PySide6 | Medium       | Good          | Qt-dependent             |
| Electron       | High         | Good          | Good                     |
| Flutter        | Medium       | Very good     | Very good                |
| Go/Wails       | Low–medium   | Good          | WebView-dependent        |

There are no universal winners here. For example, a Qt Widgets application with a simple interface may be lighter than a GPUI application with a large image cache. Actual benchmarks need the same application and workload.

## **5. Cross-platform support: How much do you really share?**

Cross-platform doesn't necessarily mean identical code or identical experience everywhere.

There are three distinct approaches:

**Approach A — Native platform widgets**

The framework uses platform-specific controls.

[Files – GNOME 应用](https://images.openai.com/static-rsc-4/PAhQ9LofsKJVVZiedeyddSQtcV4Vn_yRQiDG1GLiozt3D7b9uuGUc54sdxuxyTnH1xrWue2iAIQiFmPZX1hmy27rQeHS0i_woWimSlEp03BYQGNa7URISzVZ5iCDwakzXpmjSRzY33cFcsLQhUuHBEA5Y_1JkKBikpDBD26D7lo?purpose=inline)

[Lernprogramm zu WinUI-Notizen – Einführung - Windows apps | Microsoft Learn](https://images.openai.com/static-rsc-4/hKht0BV0dCrDsHstILXpFDgvdxpLo-HiVkLahF4WGqFI2_yde_AKoNb24-KYwx6H4895va54AvdYB8lospiCU1BOiNDvBxosStODzYzFIl4a33bOmTk5OUuzcdMco6YFjbezCn9n3-7M-SExkv5v3yyHCKqMwEnNvdNE8yaxNTI?purpose=inline)

[Apple Design Resources - Apple Developer](https://images.openai.com/static-rsc-4/Zc2llBzE5Ktd-EiMV_SNDQ-C6oMztMZto2hkLsk4IyvlvYrd1i31UhfK9s0YIVgcYq9ZWHcnMJ3DFg2eJe6XPg-NO5Ux612cRBj4h1b3Cz603NxMk27YP59A7h8VcYYMIyBN_os2qMBD5GLRgd2S4Za0UV-uv_xh-7fzcFcW3jU?purpose=inline)

9

Examples: GTK, wxWidgets, Qt Widgets.

**Advantage:** Native conventions and integration.

**Disadvantage:** UI appearance and behaviour can differ between platforms.

**Approach B — Custom-rendered UI**

The framework draws its own controls and visual elements.

[Zed: A Next-Gen Rust-Based Open Source Code Editor With AI](https://images.openai.com/static-rsc-4/pVgPbskR8CZD2WryNyyyNw5nOJ45RdogoPDKVlI4aakEm-UkZgB9XjM2eftvbYjs2Fpq1XDh88Tr4im6tDRknge59gsBC1naopA5cEWmulE73LQZY5uskIkdFMcIMfoBjFNeULsJleJTwReipajIk9GGwXMiWuz6DYw9iCGLzcg?purpose=inline)

[Flokk Contacts Showcase](https://images.openai.com/static-rsc-4/Ky5XJAjMOG3EzrAZXUJvHolv2jZcm78BI-Z_o7EbPnFUY9gw9eu55_62aOBEBiVpvCPQ23wZ6q-4DYxYviyzV_edgZcSnhpZx-OWs_o7--Xy4UlXZOXQMINFh7siAJzziOtk45C1EqdlIkBRGMYw5v80MjBcmZmCvM3vjMWybRk?purpose=inline)

[GitHub - AvaloniaUI/Avalonia: Develop Desktop, Embedded, Mobile and WebAssembly apps with C# and XAML. The future of .NET UI · GitHub](https://images.openai.com/static-rsc-4/MzjBwmBar_9A8wl_O6le224ZZ6vZXvpONDKhBnkjNrp5oq8WNslzWgfZrxI8vchGijLg61Rxbvhtm_MuXMu0Zz4zQhfl1CoR4e34iOWSBqs9xwUbAyklZoOpyI7-8e5I5S3ItjwenGs7r3_05H9VS7t8xJAmp8D8GVsoaU6ayvc?purpose=inline)

11

Examples: GPUI, Flutter, Slint, Avalonia, Qt Quick.

**Advantage:** Consistent design across platforms.

**Disadvantage:** You must implement or integrate more platform-specific behaviour yourself.

**Approach C — Web-based UI**

The framework displays web content inside a desktop window.

[FAQ de navegação por teclado – Discord](https://images.openai.com/static-rsc-4/wziPLLIlc7YT4d3PVt8pDatHt-kLRadAM0JaS1OaGJmRPhd6DBSqTzzisB5RguPFBZtfsQDrBoVocresJS1-_WFEW1z8-XoXeMGxIj5yTdS1qLQPArcm3XRH9TzR30FyZfBZr1EpKIejo22OBz67tkNxI8VFOgS3jFbtX_lON3c?purpose=inline)

[GitHub - mbenja/tauri-todo-app: A simple desktop to-do list application written with React and Rust. · GitHub](https://images.openai.com/static-rsc-4/-Bjiuu9gMraUpspCNQGLkgnSdvCjvuBmME3oU-9WZJbuaffqnLGr_Uc7Ey-mWCp9ckYHs7bu-WKWcx_fjRNu79ypLNW-0t4PH9a9FlDq7bbQ7dt4_W2krjFVhhjHUrixonET0SEfeAGnBfBmhGAXFCZHNjblj7FZh7qY1R9G7Sg?purpose=inline)

[01 - Initial Setup](https://images.openai.com/static-rsc-4/Eob9Qz1fIOwpLD56ZXC0QRb7DKXGUtr5Bgb5kO6nIXeLDc0b0tQIYXX8wJh75hdxSdjmhtHMGul9Iv2hLWqQgbUMg7FbIc5EAb3mrYOblhwOGKr5rUvbIn2mCY3wm8HkBnK7W0icZ_-ptG78c6LWvU34le37_VdEq9MNmtzPQ98?purpose=inline)

6

Examples: Electron, Tauri, Wails, Dioxus Desktop.

**Advantage:** Huge web ecosystem and rapid development.

**Disadvantage:** WebView differences, browser rendering and integration boundaries.

### **Platform coverage**

| Technology            | Linux | Windows | macOS | Android                      | iOS                          |
| --------------------- | ----- | ------- | ----- | ---------------------------- | ---------------------------- |
| Electron              | Yes   | Yes     | Yes   | No                           | No                           |
| Tauri                 | Yes   | Yes     | Yes   | Yes                          | Yes                          |
| GPUI                  | Yes   | Yes     | Yes   | Experimental/not mature      | Experimental                 |
| Qt                    | Yes   | Yes     | Yes   | Yes                          | Yes                          |
| GTK                   | Yes   | Yes     | Yes   | No mainstream desktop target | No                           |
| Slint                 | Yes   | Yes     | Yes   | Yes                          | Yes                          |
| Flutter               | Yes   | Yes     | Yes   | Yes                          | Yes                          |
| Avalonia              | Yes   | Yes     | Yes   | Yes                          | Yes                          |
| Compose Multiplatform | Yes   | Yes     | Yes   | Yes                          | Yes                          |
| JavaFX                | Yes   | Yes     | Yes   | No                           | No                           |
| PySide6               | Yes   | Yes     | Yes   | No mainstream support        | No mainstream support        |
| wxWidgets             | Yes   | Yes     | Yes   | No                           | No                           |
| Wails                 | Yes   | Yes     | Yes   | No mainstream mobile support | No mainstream mobile support |

The table represents framework support, not equal feature maturity on every platform.

For example, Avalonia distinguishes its platform support into tiers, while Compose Multiplatform has explicit version and architecture requirements.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.avaloniaui.net\&sz=32)

Avalonia Docs+4



## **6. The overall engineering trade-off**

This is the most important table in this comparison.

I've assigned qualitative scores to represent the balance between development effort and resulting capabilities.

Higher is better. These are my engineering assessments, not benchmark scores or measured industry statistics.

| Technology      | Development ease | Lightweight potential | Native integration | Cross-platform | Ecosystem |
| --------------- | ---------------- | --------------------- | ------------------ | -------------- | --------- |
| Qt/C++          | 3/5              | 5/5                   | 5/5                | 5/5            | 5/5       |
| Qt/QML          | 4/5              | 4/5                   | 4/5                | 5/5            | 5/5       |
| GTK/C           | 2/5              | 5/5                   | 5/5                | 3/5            | 4/5       |
| GPUI/Rust       | 2/5              | 4/5                   | 3/5                | 4/5            | 2/5       |
| Slint/Rust      | 3/5              | 5/5                   | 3/5                | 5/5            | 3/5       |
| Iced/Rust       | 2/5              | 4/5                   | 3/5                | 4/5            | 2/5       |
| Avalonia/C#     | 4/5              | 3/5                   | 4/5                | 5/5            | 4/5       |
| Flutter/Dart    | 4/5              | 3/5                   | 3/5                | 5/5            | 5/5       |
| Tauri/Rust + TS | 4/5              | 4/5                   | 4/5                | 5/5            | 5/5       |
| Electron/TS     | 5/5              | 2/5                   | 3/5                | 5/5            | 5/5       |
| PySide6/Python  | 5/5              | 3/5                   | 4/5                | 5/5            | 5/5       |
| JavaFX          | 4/5              | 3/5                   | 3/5                | 4/5            | 4/5       |
| Compose/Kotlin  | 3/5              | 3/5                   | 4/5                | 5/5            | 4/5       |
| wxWidgets/C++   | 3/5              | 5/5                   | 5/5                | 5/5            | 4/5       |

The scores deliberately reward a framework's complete development experience, not just its theoretical runtime performance.

## **7. What would I choose for different applications?**

| Application type                       | My first choice | Alternative           |
| -------------------------------------- | --------------- | --------------------- |
| Linux system utility                   | GTK / Rust GTK  | Qt                    |
| Modern media player                    | Qt Quick        | GPUI                  |
| Lightweight file manager               | GTK             | Qt Widgets            |
| Code editor                            | GPUI            | Qt                    |
| Modern cross-platform productivity app | Tauri           | Avalonia              |
| Professional desktop application       | Qt              | Avalonia              |
| Multimedia application                 | Qt + libmpv     | GTK + libmpv          |
| Cross-platform mobile + desktop        | Flutter         | Compose Multiplatform |
| Quick personal utility                 | PySide6         | Tauri                 |
| Hardware/embedded interface            | Slint           | Qt                    |
| Windows-specific utility               | C# / WPF        | WinUI                 |

These are starting-point recommendations, not exclusive capabilities.

## **8. What makes sense for a Nuvio rewrite?**

Let's evaluate the actual project rather than choosing a framework based on language popularity.

You want:

- Visually rich movie and series catalogues.
- Smooth scrolling and animations.
- Poster and backdrop loading.
- Metadata and addon integrations.
- Multiple profiles.
- Media playback.
- Subtitle integration.
- Cross-platform desktop support.
- Reasonable RAM and CPU usage.

Here is my shortlist.

**1. Qt Quick + C++**

Most balanced mature option

[QML Media Player Example](https://images.openai.com/static-rsc-4/qU9pmPFzCgrpHbC3pu4knWpP176fa2GMQ5hu2Ojr50XLUyk9B6MAKzHy-WR7yTmIkq5zqBLPG5mPrJS5l-iBugvRT4vOIbDQQLCn-dtOcdlfv-OhRdTY_N-CpH2DK-h8NrLzOQny6LakAbRAB6172Oa2B9lNVwpnX__U5IUEL8U?purpose=inline)

[qt.developpez.com](https://qt.developpez.com/doc/6.5/qtmultimedia-video-mediaplayer-example/?utm_source=chatgpt.com)

- Mature graphics and multimedia ecosystem.
- Excellent UI development through QML.
- Mature platform integrations.
- C++ can handle performance-sensitive operations.
- Can integrate libmpv.

**Downside:** C++ complexity, Qt learning curve and licensing considerations.

**2. GPUI + Rust**

Most interesting experimental option

[Zed: A Next-Gen Rust-Based Open Source Code Editor With AI](https://images.openai.com/static-rsc-4/pVgPbskR8CZD2WryNyyyNw5nOJ45RdogoPDKVlI4aakEm-UkZgB9XjM2eftvbYjs2Fpq1XDh88Tr4im6tDRknge59gsBC1naopA5cEWmulE73LQZY5uskIkdFMcIMfoBjFNeULsJleJTwReipajIk9GGwXMiWuz6DYw9iCGLzcg?purpose=inline)

[itsfoss.com](https://itsfoss.com/news/zed-editor/?utm_source=chatgpt.com)

- Rust throughout the application.
- Custom modern interface.
- No Chromium runtime.
- Strong memory-safety properties.
- Good fit for a custom media interface.

**Downside:** Smaller ecosystem, pre-1.0 API, more integration work.

**3. Tauri + TypeScript + Rust**

[Ferrix – Modern Download Manager](https://images.openai.com/static-rsc-4/K5a6j4_T0nf8vm0xAY9i1PGgLPSUV_sOj-moW7wbJQMonjVgMGVQa6Z68b0zapMvbtmF1pBwBwvL5u2GJoHL7OuZPkD4ddAcrQX0QpO0_fgYquxqGe0eoI43ixiIPtHwmnZrElPxw7JvSgGLda1nv1JVG4LpwJP5eSpOhngyK8w?purpose=inline)

[mehrantaslimi.github.io](https://mehrantaslimi.github.io/Ferrix/?utm_source=chatgpt.com)

- Fast UI development.
- Huge web ecosystem.
- Rust backend.
- Smaller packaging overhead than Electron.
- Mature frontend libraries.

**Downside:** Still a WebView application; not a completely native Rust UI.

**4. Slint + Rust**

[Blog](https://images.openai.com/static-rsc-4/kHHcrSGxa6rojrJ0VnNcJ_Fm9BgWS_E4xv7TWVc-qEUNf7QuON9sj42yV50jrva5NWufQbIs22I9-epBMuY3b_v7M1pdh4vk--w8hIBiHiGUYJ2g_Bh6er4BMBQkzQTMv1OL5GLCZKNlBeqe4wm7MgOBzJpWxRJNP8Exkf-cANY?purpose=inline)

[slint.dev](https://slint.dev/blog/?utm_source=chatgpt.com)

- Compact UI architecture.
- Rust application logic.
- Desktop and mobile targets.
- Declarative UI.
- Interesting for custom media interfaces.

**Downside:** Smaller ecosystem and fewer ready-made components than Qt.

### **One architectural detail: Video playback**

For any of these choices, I would keep the playback engine independent of the UI framework.

For example:

```
Application
    |
    +-- UI framework
    |
    +-- Application core
    |      |
    |      +-- Metadata
    |      +-- Addons
    |      +-- Profiles
    |      +-- Storage
    |
    +-- Playback abstraction
           |
           +-- libmpv
```

This prevents the UI framework from dictating your media architecture.

It also makes it possible to replace GPUI with Qt later without rewriting your metadata, networking and application logic.

## **9. My final assessment**

If I were evaluating these technologies purely on the relationship between engineering investment and the resulting application, I'd group them like this:

| Category                             | Technologies           |
| ------------------------------------ | ---------------------- |
| Best mature native balance           | Qt                     |
| Best Linux desktop integration       | GTK                    |
| Best modern Rust desktop experiment  | GPUI                   |
| Best compact Rust UI option          | Slint                  |
| Best lightweight web-hybrid approach | Tauri                  |
| Best rapid desktop development       | PySide6                |
| Best cross-platform custom UI        | Flutter                |
| Best .NET desktop alternative        | Avalonia               |
| Best conventional native controls    | wxWidgets / Qt Widgets |

**My strongest conclusion is that GPUI isn't the obvious winner. Qt is probably the safer overall investment for a serious cross-platform media application. GPUI is attractive when you specifically value Rust, custom rendering and are willing to pay the ecosystem and maintenance costs.**

### **Primary documentation and project references**

- [Qt 6 documentation](https://doc.qt.io/qt-6/?utm_source=chatgpt.com)
- [GTK 4 documentation](https://docs.gtk.org/gtk4/?utm_source=chatgpt.com)
- [GPUI source code](https://github.com/zed-industries/gpui?utm_source=chatgpt.com)
- [Slint documentation](https://slint.dev/?utm_source=chatgpt.com)
- [Tauri documentation](https://v2.tauri.app/?utm_source=chatgpt.com)
- [Flutter documentation](https://docs.flutter.dev/?utm_source=chatgpt.com)
- [Avalonia documentation](https://docs.avaloniaui.net/?utm_source=chatgpt.com)
- [Iced documentation](https://docs.rs/iced/latest/iced/?utm_source=chatgpt.com)
- [PySide6 documentation](https://doc.qt.io/qtforpython-6/?utm_source=chatgpt.com)
- [Kotlin Multiplatform documentation](https://kotlinlang.org/docs/multiplatform.html?utm_source=chatgpt.com)

The central takeaway: **Choose the framework that minimises total lifetime engineering cost, not the one that produces the smallest executable or uses the least RAM in an isolated test.**
