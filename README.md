<p align="center">
  <img src="images/hero.png" alt="Peeko, a small orange desk screen with a pet, a clock and three usage rings" width="100%">
</p>

<p align="center">
  <a href="https://github.com/longdpt2708/peeko-releases/releases/latest"><img src="https://img.shields.io/github/v/release/longdpt2708/peeko-releases?style=for-the-badge&label=release&labelColor=1b1c20&color=ff6a13&logo=github&logoColor=white" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/works%20with-Claude%20Code-C0805C?style=for-the-badge&labelColor=1b1c20&logo=claude&logoColor=white" alt="Works with Claude Code">
  <img src="images/badge-codex.svg" alt="Works with Codex">
  <br>
  <img src="https://img.shields.io/badge/board-ESP32%20%C2%B7%20CYD-434750?style=for-the-badge&labelColor=1b1c20&logo=espressif&logoColor=white" alt="Board: ESP32 CYD">
  <img src="https://img.shields.io/badge/runs%20on-macOS-434750?style=for-the-badge&labelColor=1b1c20&logo=apple&logoColor=white" alt="Runs on macOS">
  <img src="https://img.shields.io/badge/updates-USB%20%C2%B7%20WiFi-434750?style=for-the-badge&labelColor=1b1c20" alt="Updates over USB or WiFi">
  <br>
  <img src="https://img.shields.io/badge/speaks-English%20%C2%B7%20Tiếng%20Việt-434750?style=for-the-badge&labelColor=1b1c20" alt="English and Vietnamese">
</p>

<p align="center">
  <b><a href="#install">Install</a></b> ·
  <b><a href="#what-it-shows">What it shows</a></b> ·
  <b><a href="#make-it-yours">Themes</a></b> ·
  <b><a href="#updates">Updates</a></b> ·
  <b><a href="#tiếng-việt">Tiếng Việt</a></b>
</p>

Peeko sits on your desk and shows how much of your Claude Code and Codex limits you have used, what your session is doing, and when it needs you.

<p align="center">
  <img src="images/demo.gif" alt="The Peeko screen moving: a turn from thinking to finished, today, seven days, projects, Codex, and the standby clock" width="516">
</p>

## What it shows

| | | |
|:---:|:---:|:---:|
| <img src="images/screen-thinking.png" alt="The pet looks around, beside three rings"> | <img src="images/screen-tool.png" alt="The pet works at a laptop and sweats, and the row says when the limit runs out"> | <img src="images/screen-needs-you.png" alt="The pet stands up and waves"> |
| **Thinking** | **Using a tool**, a limit nearly gone | **Needs you** |
| <img src="images/screen-done.png" alt="A green tick, how long the turn took and the tokens it used"> | <img src="images/screen-helpers.png" alt="Three small pets around the big one"> | <img src="images/screen-codex.png" alt="The Codex page with Codex's own icon"> |
| **Finished**: how long, how many tokens | **Sub-agents**, a small pet for each | **Codex**, a swipe up or down |
| <img src="images/screen-today.png" alt="Tokens in, tokens out and actions today"> | <img src="images/screen-week.png" alt="Seven bars, today in orange"> | <img src="images/screen-projects.png" alt="Three projects with a bar each"> |
| **Today**, a tap on the rings | **Seven days**, a second tap | **By project**, a third tap |
| <img src="images/screen-standby.png" alt="A big clock over the sleeping pet at night, with a bar for each limit"> | <img src="images/screen-chat.png" alt="A Claude Desktop chat with today's tokens"> | <img src="images/screen-guide.png" alt="The guide pointing at the rings"> |
| **Standby**, after five quiet minutes | **A Claude Desktop chat** | **The guide**, the first time |

- **Three rings:** your five-hour limit, your weekly limit, and how full the current session is.
- **The project and the time** it has been running, under the pet.
- **Over USB or WiFi.** Set WiFi up once and the board can stand anywhere in the room.
- **English or Vietnamese**, with a 12-hour or 24-hour clock.

## What your finger does

The board shows all of this itself the first time it runs, and again from the **?** in Settings.

| Do this | And |
|---|---|
| Tap the pet | It is pleased |
| Tap the pet three times, quickly | It turns head over heels |
| Press and hold the pet | A focus timer starts; the same again stops it |
| Tap the figures | The next page: today, seven days, projects, and back to the rings |
| Tap a reminder, or a turn that has finished | It goes away |
| Tap the clock | Your open sessions, and how full each one is |
| Swipe up or down | Between Claude and Codex |
| Swipe left to right | Two big eyes; swipe back to leave them |
| Swipe right to left | Settings; swipe back, or leave it for 30 seconds |
| Touch the standby clock | The figures again |

## Make it yours

Twelve themes: Tokyo Night, Catppuccin, Rose Pine, Nord, Dracula, Gruvbox and Solarized Light among them, fitted to this small screen. Or your own colours and logo. Run `~/.peeko/bin/peeko settings` and change them in your browser.

<p align="center"><img src="images/settings-page.png" alt="The settings page: twelve themes on the left, the board in its orange case on the right" width="100%"></p>

<p align="center"><img src="images/themes.png" alt="The twelve built-in themes" width="100%"></p>

Two printed cases, orange or blue, each with a slot for a pen. The settings page draws the one you have.

<p align="center"><img src="images/cases.png" alt="The orange and the blue case, each with the pen in its slot and without it" width="100%"></p>

Four pets, and three clocks for when it is quiet.

<p align="center"><img src="images/pets.png" alt="The cat, the owl, the robot and the rabbit, each on the Peeko screen" width="100%"></p>

<p align="center"><img src="images/clocks.png" alt="The standby clock with a sky, with hands, and with plain figures" width="100%"></p>

The pet can also remind you to rest your eyes, drink water and stand up, and keep a focus timer: press and hold it to start one, or set them all in Settings, Reminders on the board. Tap the pet and it is pleased. Your computer can tell you when a session needs you. The reminders and the computer's notifications are off until you turn them on.

<p align="center"><img src="images/reminders.png" alt="The pet resting its eyes, drinking water and stretching, and a focus timer running" width="100%"></p>

The settings page also has your last 30 days by day, project and model, kept on your computer only, and a check that says what to do when something is not right.

<p align="center"><img src="images/settings-page-history.png" alt="History: tokens each day as bars, then projects and models" width="100%"></p>

Eight holidays bring something to the screen, and each one can be turned off.

<p align="center"><img src="images/holidays.png" alt="Blossoms at Tết, lanterns at Mid-Autumn, snow at Christmas, pumpkins and bats at Halloween" width="100%"></p>

## Install

You need a Mac, and a board that already runs Peeko, plugged in with a USB **data** cable.

**Mac with Apple silicon** (M1 or later)

```sh
curl -fL https://github.com/longdpt2708/peeko-releases/releases/latest/download/peeko-macos-arm64.tar.gz | tar xz
./peeko/peeko install
```

**Mac with Intel**

```sh
curl -fL https://github.com/longdpt2708/peeko-releases/releases/latest/download/peeko-macos-x86_64.tar.gz | tar xz
./peeko/peeko install
```

Install adds Peeko to your login items, and to Claude Code's status line and hooks.

| Command                        | What it does                                      |
| ------------------------------ | ------------------------------------------------- |
| `~/.peeko/bin/peeko status`    | Says what it found and how the board is connected |
| `~/.peeko/bin/peeko settings`  | Opens themes, pets, WiFi, reminders and history   |
| `~/.peeko/bin/peeko update`    | Updates the app                                   |
| `~/.peeko/bin/peeko pause`     | Lets go of the USB cable for 10 minutes           |
| `~/.peeko/bin/peeko uninstall` | Takes it all out again                            |

> [!NOTE]
> The app is not signed with an Apple certificate, so macOS may warn you the first time. There are no Linux or Windows files yet.

## Updates

The board offers a new version on its own screen, or look in **Settings > About** on the board. The app and the board update together, over USB or WiFi.

The app checks a signature on every update of itself, and the board starts only firmware signed with Peeko's key.

<details>
<summary>What the files in a release are</summary>

| File                                 | For                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `peeko-macos-arm64.tar.gz`           | The app, for Macs with Apple silicon                                                             |
| `peeko-macos-x86_64.tar.gz`          | The app, for Macs with Intel                                                                     |
| `peeko-fw.bin`                       | What the app sends to a board that already runs Peeko. It is not enough to set up an empty board |
| `manifest.json`, `manifest.json.sig` | The version, the checksums and their signature                                                   |

This repository holds install files only. The "Source code" archives GitHub adds to every release contain just this page.

</details>

---

## Tiếng Việt

Peeko là màn hình nhỏ để bàn, cho bạn biết đã dùng bao nhiêu hạn mức Claude Code và Codex, phiên đang làm gì, và khi nào đang chờ bạn.

**Cài đặt**

Bạn cần một máy Mac và một board đã chạy Peeko, cắm bằng cáp USB **có truyền dữ liệu**.

Mac chip Apple (M1 trở lên):

```sh
curl -fL https://github.com/longdpt2708/peeko-releases/releases/latest/download/peeko-macos-arm64.tar.gz | tar xz
./peeko/peeko install
```

Mac chip Intel:

```sh
curl -fL https://github.com/longdpt2708/peeko-releases/releases/latest/download/peeko-macos-x86_64.tar.gz | tar xz
./peeko/peeko install
```

**Sau khi cài**

| Lệnh                           | Để làm gì                                    |
| ------------------------------ | -------------------------------------------- |
| `~/.peeko/bin/peeko status`    | Xem app và board đã kết nối chưa             |
| `~/.peeko/bin/peeko settings`  | Đổi theme, thú cưng, WiFi, nhắc nhở, lịch sử |
| `~/.peeko/bin/peeko update`    | Cập nhật app                                 |
| `~/.peeko/bin/peeko pause`     | Nhả cáp USB trong 10 phút, để nạp từ web     |
| `~/.peeko/bin/peeko uninstall` | Gỡ sạch                                      |

- **Thao tác trên board:** chạm vào thú cưng là nó vui, chạm nhanh ba lần là nó lộn một vòng, nhấn giữ để bắt đầu hoặc dừng giờ tập trung. Chạm vào số liệu để xem trang kế, chạm vào đồng hồ để xem các phiên đang mở. Vuốt lên hoặc xuống để đổi giữa Claude và Codex, vuốt từ trái sang phải để hiện hai con mắt, vuốt từ phải sang trái để mở Cài đặt. Bấm dấu **?** trong Cài đặt để xem lại hướng dẫn.
- **Đổi sang tiếng Việt:** trên board, vào **Settings > Display > Language**.
- **Đổi theme:** có 12 theme, như Tokyo Night, Catppuccin, Nord, Dracula. Chạy `~/.peeko/bin/peeko settings`, vào **Giao diện**, rê chuột lên theme nào thì board hiện thử theme đó.
- **Đổi thú cưng và đồng hồ chờ:** trên board vào **Cài đặt > Thú cưng**, hoặc trên web vào **Giao diện > Thú cưng**. Có mèo, cú, robot, thỏ và ba kiểu đồng hồ.
- **Nhắc nghỉ và giờ tập trung:** bật trên board trong **Cài đặt > Nhắc nhở**, hoặc trên web trong **Board > Nhắc nhở**. Nhấn giữ thú cưng trên board để bắt đầu giờ tập trung.
- **Lịch sử 30 ngày:** xem theo ngày, dự án và model. Số liệu chỉ nằm trên máy bạn.
- **Cập nhật:** khi có bản mới, board sẽ hỏi trên màn hình. Bạn cũng có thể vào **Cài đặt > Thông tin**. App và board cập nhật cùng lúc, qua cáp hoặc WiFi.
- **Lần đầu mở,** máy Mac có thể hiện cảnh báo vì app chưa có chứng chỉ của Apple.
- **Linux và Windows** hiện chưa có file cài.

---

## Licence

Not affiliated with Anthropic or OpenAI. The pictures are drawn by the firmware's own code, with example figures.
