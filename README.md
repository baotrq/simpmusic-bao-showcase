<div align="center">

<img src="assets/banner-grey.png" alt="Nhạc Nhẽo: a music client that feels handmade. Three phones showing synced lyrics, the player and a two-cover crossfade." />

# Nhạc Nhẽo

**A music client that feels handmade.**
No ads. Music keeps playing with the screen off. Lyrics that light up word by word, translated into your language.

<br />

<a href="https://github.com/baotrq/simpmusic-bao-showcase/releases/latest/download/SimpMusic-arm64-v8a.apk"><img src="assets/download-android.svg" width="340" alt="Download for Android, about 30 MB" /></a>
<a href="https://nhacnheo.pages.dev/download/windows-setup"><img src="assets/download-windows.svg" width="340" alt="Download for Windows, about 145 MB" /></a>
<a href="https://nhacnheo.pages.dev/download/mac-arm"><img src="assets/download-mac-apple-silicon.svg" width="340" alt="Download for Apple Silicon Mac (M1 or later), about 265 MB" /></a>
<a href="https://nhacnheo.pages.dev/download/mac-intel"><img src="assets/download-mac-intel.svg" width="340" alt="Download for Intel Mac, about 275 MB" /></a>
<a href="#iphone-and-ipad"><img src="assets/download-iphone.svg" width="340" alt="Get it on iPhone or iPad, iOS 16 or later: how to sign and install it" /></a>

**Android, Windows, Mac, iPhone and iPad. There is no Linux version.**<br />
<sub>Dành cho Android, Windows, Mac, iPhone và iPad. Không có bản cho Linux.</sub><br />
<sub>Which Mac? Apple menu → About This Mac: <b>Chip: Apple M…</b> is Apple Silicon, <b>Processor: Intel</b> is Intel.</sub>

<br />
<br />

[![Releases](https://img.shields.io/badge/All_releases-2B2B2E?style=for-the-badge&logo=github)](https://github.com/baotrq/simpmusic-bao-showcase/releases)
[![Based on SimpMusic](https://img.shields.io/badge/Based_on-SimpMusic-2B2B2E?style=for-the-badge)](https://github.com/maxrave-dev/SimpMusic)

![Platform](https://img.shields.io/badge/Android_8%2B_·_Windows_·_macOS_15%2B_·_iOS_16%2B-2B2B2E?style=flat-square&logo=android&logoColor=white)
![Languages](https://img.shields.io/badge/English%20·%20Tiếng%20Việt-2B2B2E?style=flat-square)
![License](https://img.shields.io/badge/GPL--3.0-2B2B2E?style=flat-square)

<sub>Installs next to the official SimpMusic app and keeps its own data.</sub>

</div>

<br />

## ✨ Why you'd want it

- ⚡ **Music starts fast.** Tap to sound went from 3.10 s to 1.29 s on Wi-Fi, and from 4.40 s to 2.12 s on mobile data.
- 🎨 **Three players, your pick.** Classic, Material 3 Expressive, or an Apple Music style with art that melts into the page.
- 💿 **A crossfade you can see.** While two songs blend, their covers sit side by side and sparks of each cover's colour drift between them.
- 🎤 **Lyrics done properly.** Synced word by word, romanized (pinyin and more), and AI translations written to be sung, not word-for-word.
- ✍️ **Lyrics wrong? Fix them.** Pick another source for that one song, turn them off, or tap along to time them yourself.
- 🎧 **Serious audio.** Up to 256 kbps with YouTube Premium, a ten-band equalizer, AutoEq headphone profiles, crossfade, DJ-style transitions.
- 📥 **Offline and everywhere.** Downloads, SponsorBlock, Spotify Canvas, Google Cast, and song recognition from the search bar.
- 🚗 **Made for real life.** Car mode with a self-filling offline library, a car LED strip that follows the album art, and music that follows me from phone to phone.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="assets/player-apple.jpg" width="240" alt="The Apple Music style player: full-width album art dissolving into the page, with the current lyric line above the progress bar" /><br /><b>Art that melts into the page</b></td>
<td width="33%" align="center"><img src="assets/crossfade.jpg" width="240" alt="A crossfade between two songs: both covers side by side with glowing particles flowing between them" /><br /><b>Watch one song become the next</b></td>
<td width="33%" align="center"><img src="assets/lyrics-synced.jpg" width="240" alt="Vietnamese lyrics over a blurred album cover, the current line bright and the others softly out of focus" /><br /><b>Lyrics you can sing along to</b></td>
</tr>
</table>

</div>

<sub>Credit where it's due: the app itself, streaming, downloads, the equalizer, Cast, song recognition and much more come from <a href="https://github.com/maxrave-dev/SimpMusic">SimpMusic by maxrave-dev</a> and its contributors. What I added is listed in <a href="#under-the-hood">Under the hood</a>.</sub>

<br />

## 📲 Install

> [!IMPORTANT]
> **On an iPhone or iPad you sign the app yourself**, with a computer, so it takes a few more steps than the others. There is no Linux version. / **Trên iPhone và iPad, bạn phải tự ký ứng dụng** bằng máy tính nên cần thêm vài bước. Không có bản cho Linux.

### Android

1. Open this page **on your Android phone** and tap **[Download](https://github.com/baotrq/simpmusic-bao-showcase/releases/latest/download/SimpMusic-arm64-v8a.apk)**.
2. Open the downloaded `SimpMusic-arm64-v8a.apk`, from the notification or from **Files → Downloads**.
3. If asked, allow installing from this source, then go back.
4. Tap **Install**. If Google Play Protect warns you, choose **More details → Install anyway**. It warns because this build isn't from the Play Store.
5. Open **Nhạc Nhẽo**. That's it: no account needed to start listening.

<details>
<summary><b>🇻🇳 Cách cài bằng tiếng Việt</b></summary>
<br />

1. Mở trang này **trên điện thoại Android** và bấm **[tải về](https://github.com/baotrq/simpmusic-bao-showcase/releases/latest/download/SimpMusic-arm64-v8a.apk)**.
2. Khi tải xong, mở file `SimpMusic-arm64-v8a.apk` (trong thông báo, hoặc ứng dụng **Tệp / Files → Tải xuống**).
3. Nếu điện thoại hỏi, chọn **Cài đặt** → bật **Cho phép từ nguồn này**, rồi quay lại.
4. Bấm **Cài đặt**. Nếu Google Play Protect cảnh báo, chọn **Thêm chi tiết → Vẫn cài đặt**.
5. Mở ứng dụng **Nhạc Nhẽo** là nghe được ngay, không cần tài khoản.

Muốn đổi ngôn ngữ: **Cài đặt → Giao diện → Ngôn ngữ**.

</details>

<sub>The button gets the arm64 build, which fits most phones. If it won't install, use the <code>universal</code> file from <a href="https://github.com/baotrq/simpmusic-bao-showcase/releases/latest">the latest release</a>; it runs on any device but is larger.</sub>

### Windows

1. Download **[the installer](https://nhacnheo.pages.dev/download/windows-setup)** and double-click it.
2. If Windows shows **Windows protected your PC**, click **More info** → **Run anyway**.
3. Click **Next** → **Install**. The app opens by itself, and you'll find it in the Start Menu as **Nhạc Nhẽo**.

It needs no admin rights. It isn't signed with a paid certificate, which is why Windows asks at step 2.

Already have the version from the earlier zip? Install this one, then remove the old **SimpMusic** in **Settings** → **Apps**. Your likes, playlists and settings stay.

<details>
<summary><b>Smart App Control blocks the installer?</b></summary>
<br />

A PC with Smart App Control on may refuse the installer with no way around it. The older **2.7.0.1** comes as a zip you can install by hand instead:

1. Download **[SimpMusic-Windows-installer.zip](https://nhacnheo.pages.dev/download/windows)**.
2. Before opening it, right-click the zip → **Properties**, tick **Unblock** at the bottom, then **OK**. Skip this and Smart App Control blocks the installer. No **Unblock** box means the file isn't blocked, so just go on.
3. Right-click the zip → **Extract All** → **Extract**.
4. In the extracted folder, double-click **install.bat** and click **Yes** when Windows asks for admin rights. It installs the app and opens it, and you'll find it in the Start Menu as **SimpMusic**. If you had the old `.msi` version, it removes that too.

If Windows still says Smart App Control blocked `install.bat`, install by hand from the same folder:

1. Double-click **simpmusic.crt** → **Install Certificate** → **Local Machine** → **Next** → **Place all certificates in the following store** → **Browse** → **Trusted People** → **OK** → **Next** → **Finish**.
2. Double-click the **.msix** file → **Install**.

The app is signed with its own certificate rather than a paid one, so this PC has to be told to trust it once. That is what `install.bat` or step 1 does.

</details>

<details>
<summary><b>🇻🇳 Cách cài trên Windows bằng tiếng Việt</b></summary>
<br />

1. Tải **[trình cài đặt](https://nhacnheo.pages.dev/download/windows-setup)** về rồi bấm đúp để mở.
2. Nếu Windows hiện **Windows protected your PC**, bấm **More info** → **Run anyway**.
3. Bấm **Next** → **Install**. Ứng dụng sẽ tự mở, sau này bạn tìm thấy nó trong Start Menu với tên **Nhạc Nhẽo**.

Trình cài đặt không cần quyền quản trị. Nó chưa được ký bằng chứng chỉ trả phí nên Windows mới hỏi ở bước 2.

Đang dùng bản cài từ file zip trước đây? Cài bản này xong thì gỡ **SimpMusic** cũ trong **Settings** → **Apps**. Nhạc đã thích, playlist và cài đặt vẫn giữ nguyên.

**Smart App Control chặn trình cài đặt?** Máy bật Smart App Control có thể chặn hẳn file này. Khi đó bạn có thể cài bản cũ hơn, **2.7.0.1**, từ file zip:

1. Tải **[SimpMusic-Windows-installer.zip](https://nhacnheo.pages.dev/download/windows)** về.
2. Trước khi mở, chuột phải vào file zip → **Properties**, tích ô **Unblock** ở dưới cùng rồi bấm **OK**. Bỏ qua bước này thì Smart App Control sẽ chặn trình cài đặt. Nếu không thấy ô **Unblock** thì file không bị chặn, cứ làm tiếp.
3. Chuột phải vào file zip → **Extract All** → **Extract**.
4. Trong thư mục vừa giải nén, bấm đúp vào **install.bat** rồi chọn **Yes** khi Windows hỏi quyền quản trị. Ứng dụng sẽ được cài và tự mở, sau này bạn tìm thấy nó trong Start Menu với tên **SimpMusic**. Nếu máy có bản `.msi` cũ, bản đó cũng sẽ được gỡ.

Nếu Windows vẫn báo Smart App Control đã chặn `install.bat`, hãy cài thủ công trong cùng thư mục:

1. Bấm đúp **simpmusic.crt** → **Install Certificate** → **Local Machine** → **Next** → **Place all certificates in the following store** → **Browse** → **Trusted People** → **OK** → **Next** → **Finish**.
2. Bấm đúp file **.msix** → **Install**.

Ứng dụng được ký bằng chứng chỉ riêng chứ không phải chứng chỉ trả phí, nên máy cần được báo là tin chứng chỉ này một lần. `install.bat` hoặc bước 1 ở trên làm việc đó.

</details>

<br />

### Mac

Needs macOS 15 Sequoia or later.

1. Download the version for your Mac. Not sure which? Click the Apple menu → **About This Mac**: **Chip: Apple M…** means Apple Silicon, **Processor: Intel** means Intel.
   - **[Apple Silicon (M1 or later)](https://nhacnheo.pages.dev/download/mac-arm)**
   - **[Intel](https://nhacnheo.pages.dev/download/mac-intel)**
2. Open the downloaded `.dmg` and drag **SimpMusic** onto **Applications**.
3. Open SimpMusic from Applications. If your Mac asks whether to open an app downloaded from the internet, click **Open**. It's signed and checked by Apple, so there's no other warning.

On a Mac it's called **SimpMusic**, not Nhạc Nhẽo. If you already have the official SimpMusic desktop app, this replaces it and keeps its library and settings.

<details>
<summary><b>🇻🇳 Cách cài trên Mac bằng tiếng Việt</b></summary>
<br />

Cần macOS 15 Sequoia trở lên.

1. Tải bản phù hợp với máy. Không chắc máy bạn là loại nào? Bấm menu Apple → **About This Mac** (Giới thiệu về máy Mac này): thấy **Chip: Apple M…** là Apple Silicon, thấy **Processor: Intel** là Intel.
   - **[Apple Silicon (M1 trở lên)](https://nhacnheo.pages.dev/download/mac-arm)**
   - **[Intel](https://nhacnheo.pages.dev/download/mac-intel)**
2. Mở file `.dmg` vừa tải rồi kéo **SimpMusic** vào **Applications**.
3. Mở SimpMusic trong Applications. Nếu máy hỏi có mở ứng dụng tải từ internet không, bấm **Open**. Bản này đã được ký và được Apple kiểm tra, nên không có cảnh báo nào khác.

Trên Mac, ứng dụng có tên **SimpMusic** chứ không phải Nhạc Nhẽo. Nếu máy bạn đã có bản SimpMusic chính thức, bản này sẽ thay thế nó và giữ nguyên thư viện cùng cài đặt.

</details>

<br />

### iPhone and iPad

Needs iOS or iPadOS 16 or later (17 for the widgets), a Windows PC or Mac, and a cable. The app isn't on the App Store, so you sign it with your own Apple ID. These steps use [Sideloadly](https://sideloadly.io); [AltStore](https://altstore.io) works too.

1. On the computer, download **[the .ipa file](https://nhacnheo.pages.dev/download/ios)** (about 35 MB) and install **[Sideloadly](https://sideloadly.io)**.
2. Connect your iPhone or iPad with the cable, unlock it and tap **Trust**.
3. Drag the `.ipa` into Sideloadly, enter your Apple ID and click **Start**.
4. On the iPhone, open **Settings** → **General** → **VPN & Device Management**, tap your Apple ID and tap **Trust**.
5. If the app asks for **Developer Mode**, turn it on in **Settings** → **Privacy & Security** → **Developer Mode**. The iPhone restarts once.

With a free Apple ID the app stops opening after **7 days**. Sign it again the same way and your library stays. To update, do the same with the newer file. Don't delete the app first, or its library goes with it.

<details>
<summary><b>🇻🇳 Cách cài trên iPhone và iPad bằng tiếng Việt</b></summary>
<br />

Cần iOS hoặc iPadOS 16 trở lên (17 nếu muốn dùng widget), một máy Windows hoặc Mac và dây cáp. Ứng dụng không có trên App Store nên bạn tự ký bằng Apple ID của mình. Các bước dưới đây dùng [Sideloadly](https://sideloadly.io); dùng [AltStore](https://altstore.io) cũng được.

1. Trên máy tính, tải **[file .ipa](https://nhacnheo.pages.dev/download/ios)** (khoảng 35 MB) và cài **[Sideloadly](https://sideloadly.io)**.
2. Cắm iPhone hoặc iPad vào máy tính, mở khóa rồi bấm **Trust** (Tin cậy).
3. Kéo file `.ipa` vào Sideloadly, nhập Apple ID của bạn rồi bấm **Start**.
4. Trên iPhone, vào **Cài đặt** → **Cài đặt chung** → **VPN & Quản lý thiết bị**, bấm vào Apple ID của bạn rồi bấm **Tin cậy**.
5. Nếu ứng dụng đòi **Chế độ nhà phát triển**, bật trong **Cài đặt** → **Quyền riêng tư & Bảo mật** → **Chế độ nhà phát triển**. Máy sẽ khởi động lại một lần.

Với Apple ID miễn phí, sau **7 ngày** ứng dụng sẽ không mở được nữa. Bạn ký lại như trên là dùng tiếp, thư viện vẫn còn. Khi có bản mới cũng làm y như vậy với file mới. Đừng xóa ứng dụng trước, vì thư viện sẽ mất theo.

</details>

<br />

## 🧭 Quick guide

All of this lives in **Settings** (the gear on Home).

### Sign in, if you want your own music

**Accounts & sync → YouTube Account → Add an account.** You get your own Home, playlists and likes. You can skip this and just search and play. Your sign-in stays on your phone: there is no server of mine involved.

### Make it look like you

<table>
<tr>
<td width="62%" valign="top">

**Appearance → Now Playing style** opens real previews; tap one to apply it. **Lyrics style** sits right next to it. The Apple Music looks need Android 12 or newer.

**Appearance → Language** switches the app's language.

The player opens in the Classic style, so try the others: the Apple Music one is what I use.

</td>
<td width="38%" align="center"><img src="assets/style-picker.jpg" width="220" alt="The Now Playing style page, previewing the Material 3 Expressive and Apple Music players" /></td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center"><img src="assets/player-classic.jpg" width="220" alt="The Classic player" /><br /><b>Classic</b></td>
<td width="33%" align="center"><img src="assets/player-m3.jpg" width="220" alt="The Material 3 Expressive player" /><br /><b>Material 3 Expressive</b></td>
<td width="33%" align="center"><img src="assets/player-apple.jpg" width="220" alt="The Apple Music style player" /><br /><b>Apple Music</b></td>
</tr>
</table>

### Get the best sound

<table>
<tr>
<td width="38%" align="center"><img src="assets/quality.jpg" width="220" alt="The audio quality popup, from Low 66 kbps to High 256 kbps with YouTube Premium" /></td>
<td width="62%" valign="top">

In **Audio & playback**:

- **Quality**: the 256 kbps options need YouTube Premium; everyone can pick up to Medium
- **Crossfade**: turn it on to get the two-cover animation, in the Apple Music style
- **Equalizer**: draw a curve, pick a preset, or import a profile for your exact headphones

</td>
</tr>
</table>

### Lyrics

- **Translate them:** add your own Gemini or OpenAI-compatible key under **Lyrics & AI → Your AI API Key**, then turn on **Use AI Lyric Translation** and set **Translation Language**. Each new translation uses your key.
- **Wrong lyrics?** In the player, tap **⋯ → Lyrics** to pick another source for that song, turn lyrics off for it, or use **Tap along**: the song restarts and you tap as each line begins.

### Stay up to date

<table>
<tr>
<td width="62%" valign="top">

**About → Check for new build** finds the newest version and installs it over the old one, keeping your data. The app doesn't check by itself, so look in here now and then.

Before changing phones or reinstalling, save your library with **Storage & backup**, and restore from the same place.

</td>
<td width="38%" align="center"><img src="assets/about-update.jpg" width="220" alt="The About page with Check for new build" /></td>
</tr>
</table>

<details>
<summary><b>Extras for tinkerers</b></summary>
<br />

- **Continue on another phone:** needs your own free Cloudflare Worker, then fill in **Accounts & sync → Playback sync**. It stays off until you do, and nothing is sent anywhere before that.
- **Car mode:** under **Developer option**. Keeps your songs offline and loads faster, using more data and storage.
- **LED strip:** inside Car mode, for Bluetooth `LEDDMX` controllers only.

</details>

> [!NOTE]
> This is an unofficial, personal build, not affiliated with YouTube, Google or the SimpMusic team, and it's provided as is. It uses YouTube's unofficial API, which can change at any time, and signing in with your account is your own call. Found a bug in this build? Tell me, not the SimpMusic team.

<br />

<a id="under-the-hood"></a>

## 🛠️ Under the hood: what I built

> [!NOTE]
> **SimpMusic** is a FOSS music client by [maxrave-dev](https://github.com/maxrave-dev) and its contributors (GPL-3.0).
> This part shows only **what I changed in my fork**: 39 commits across the app and its `core` module, October 12 – November 6, 2026.

![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin_Multiplatform-1B1B1F?style=flat-square&logo=kotlin)
![Compose](https://img.shields.io/badge/Compose_Multiplatform-1B1B1F?style=flat-square&logo=jetpackcompose)
![Bluetooth LE](https://img.shields.io/badge/Bluetooth_LE-1B1B1F?style=flat-square&logo=bluetooth)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers_+_D1-1B1B1F?style=flat-square&logo=cloudflare)
![Gemini](https://img.shields.io/badge/Gemini-1B1B1F?style=flat-square&logo=googlegemini)

<p align="center"><img src="assets/led-car.gif" alt="In a car at night: the app on the dashboard screen, and the LED strip along the dash changes colour to match each new song's album art" /></p>
<p align="center"><sub>Real footage: the dash strip goes white for a black-and-white cover, then pink, red and blue as the covers change.</sub></p>

<table>
<tr>
<td width="33%" align="center"><img src="assets/open.gif" width="240" alt="The mini player grows into the full player, then the lyrics open" /><br /><b>Grows out of the mini bar</b></td>
<td width="33%" align="center"><img src="assets/switch.gif" width="240" alt="Swiping between songs in the player; the background re-tints to each cover" /><br /><b>Swipe between songs</b></td>
<td width="33%" align="center"><img src="assets/lyrics-zh.gif" width="240" alt="A Chinese song's lyrics with pinyin and a Vietnamese translation under each line" /><br /><b>Romanized + translated lyrics</b></td>
</tr>
</table>
<p align="center"><sub>Screen recordings from my phone.</sub></p>

<br />

## 🚗💡 The car LED strip follows the music

My car has a cheap Bluetooth LED strip. Now, every time a song changes, the strip glides to the
colour of that song's album art: red cover, red cabin; blue cover, blue cabin.


### Reverse-engineering the controller

The strip's controller (`LEDDMX-…`) only talks to its own app, *LED LAMP*, with no documented
protocol. So I turned on Android's **Bluetooth HCI snoop log**, drove the official app, and read
the packets back:

| Command | Bytes (write-without-response to `FFE1` on service `FFE0`) |
| :--- | :--- |
| Handshake (sent once after connecting) | `2A 02 A1 23 45 67 56 02 AF` |
| Colour | `7B FF 07 RR GG BB 00 FF BF` |
| Brightness | `7B FF 01 LL PP 00 FF FF BF` |
| Power | `7B FF 04 0x FF FF FF FF BF` |

The app connects alongside *LED LAMP*, so neither one has to be closed for the other.

### From album art to light

```mermaid
flowchart LR
    A["Now playing<br/>artwork URL changes"] --> B["Hue histogram<br/>of saturated pixels"]
    B --> C["Dominant hue<br/>at full saturation"]
    C --> D["Walk the colour wheel<br/>2.5° every 33 ms"]
    D --> E["Scale so the strongest<br/>channel is FF"]
    E --> F["BLE write<br/>7B FF 07 RR GG BB …"]
    G["Brightness slider"] --> H["Controller's own<br/>brightness command"]
```

- **Picking the colour.** The artwork's saturated pixels are binned by hue, each bin scored together
  with its neighbours so a colour split across a bin edge isn't undercounted. Covers with under ~3%
  colourful pixels (black-and-white art) get a warm white instead of noise.
- **Full saturation, always.** On a strip, a third channel is *added white light*, not depth: a red
  cover read as `FF 07 24` looked pink. `FF 00 00` is the red it should be.
- **Walking, not jumping.** Song changes move around the colour wheel the short way, in fixed steps
  (half the wheel in ~2.4 s). Fixed steps instead of a timed fade mean a slow Bluetooth write slows
  the walk down rather than making it jump to catch up. A new song mid-walk simply carries on from
  wherever the strip is.
- **White that eases in.** Saturation moves in perceptual steps (whiteness<sup>1/2.2</sup>): stepped
  linearly, a colour → white walk read as a jump at the start, because the eye sees the first few
  percent of added white, especially the strip's strong blue, as most of the change.

### What the hardware taught me

These came from testing the controller from a laptop before writing any app code:

- 🔆 **It flickers on mid-range values.** The same yellow → white fade flickered at both 30 and 8
  writes/s whenever its strongest channel sat around `7A`, and was smooth at both rates with it
  held at `FF`. So every colour is sent at full value, and brightness is the controller's own command.
- 🌑 **Brightness byte `00` makes it jump *bright*.** The floor is 4% (byte `01`).
- 🎚️ **It has 32 coarse brightness levels and no fade of its own.** A "fade through dark" between songs
  looked stepped, so I built it, tested it, and removed it.

The LED setting lives inside **Car mode** (below), under Developer options on Android, with a live swatch
of what the strip is showing and a scanner that lists `LEDDMX` controllers nearest-first.

<br />

## 📱↔️📱 Continue on the other phone

I switch between two phones. Now whichever one I pick up opens on the song the other was playing,
at the same spot.

```mermaid
sequenceDiagram
    participant A as Phone A
    participant W as My Cloudflare Worker (D1)
    participant B as Phone B
    A->>W: PUT playback {song, queue, position}<br/>on song change, pause, every 3 min
    Note over B: fresh launch
    B->>W: GET playback
    W-->>B: newer than mine
    B->>B: restore A's queue, paused, before the player's own restore runs
    Note over B: already running
    B->>B: "Continue from Phone A" card on Home
```

- **My own server, a tiny one.** A ~50-line Cloudflare Worker storing blobs in **D1**. Not KV: KV
  allows 1,000 writes a day on the free plan and can serve a stale value for up to 60 s elsewhere;
  D1 is strongly consistent and allows 100k writes a day. The bearer key is checked in **constant time**.
- **A launch-restore gate** in `core` lets the app write the other phone's newer queue to where the
  player's restore reads it, *before* that restore runs (waiting at most 4 s).

<p align="center"><img src="assets/settings.jpg" width="360" alt="Settings: Car mode, and Playback sync with the sync server (blurred) and sync key" /></p>

### Sign-ins and the AI key, end-to-end encrypted

The same Worker carries my sign-ins (YouTube, Spotify, Discord, Last.fm) and the AI translation key,
so a new install signs itself in:

- Sealed with **AES-256-GCM** under a key derived from the sync key, so the server only ever stores ciphertext
- **Newest wins, and sync only adds.** A sign-out or a cleared key stays on its own device; a blank never overwrites a filled-in value
- **Nothing uploads until the first pull answers**, so a fresh install or an offline phone can't overwrite good settings with empty ones
- **AI-translated lyrics are shared too**: a song translated on one phone isn't paid for again on the other
- Per-song lyric fixes and my own timed lyrics sync the same way, one record per song. A phone without
  my lyrics can't erase them elsewhere: a removal has to be stated outright, and an overwritten file keeps a `.bak` copy

<br />

## 🎛️ A player rebuilt for Samsung DeX


- **Grows out of the mini player**: drag the bar up and the player follows your
  finger, the bar's glass carried over and the cover flying to its place; release to open or sink back
- **Decluttered** for a desktop-sized screen: no volume row, output capsule or bitrate line;
  play/pause right on the Lyrics and Queue headers
- **Pages slide like a carousel**, by tab order, instead of every transition sliding in from the left
- **Wide windows** (DeX, tablets, landscape, from 840 dp): the mini player sits *beside* the tabs and
  search, capped at 560 dp, and re-centres as the tabs fold
- Small things that add up: the mini bar's cover and title are a pager over the queue, tapping the
  song that's already loaded opens it instead of restarting it, and a 16:9 video thumbnail no longer
  jumps shape when the player closes. The close spring also settles within 0.02% instead of 1%, which
  used to snap the last ~20 px.

<br />

## ⚡ Faster starts, and a crossfade you can see

**Tap to audio, about twice as fast** (on a phone, signed in, itag 141):

| Network | Before | After |
| :--- | ---: | ---: |
| Wi-Fi | 3.10 s | 1.29 s |
| Mobile data | 4.40 s | 2.12 s |

- The Tidal search for BPM and key now runs in the background instead of holding up the stream; crossfade asks again when a fade is due
- The extractor starts alongside the WEB_REMIX request, and a music video's audio and video sources share one extraction
- Dropped a HEAD check that repeated the extractor's own

**The two-cover crossfade**, in the Apple Music style player: while two songs blend, the old and new
covers sit side by side with glowing particles flowing between them in each cover's colours. When the
fade ends, the new cover grows back into the full artwork. The "Crossfading" label is now a word picked
per fade (Mixing, Cooking, ...).

<br />

## ⚙️ Settings and Home

- **Settings is now pages**: a main page of six categories plus Developer options, each opening its own page and sliding like the rest of the app. Desktop shows the list and the page side by side
- **Style pickers show real screenshots**: Now Playing style and Lyrics style open pages of them, and a tap applies one
- **Choices apply on tap**: pick-one and pick-several settings open a popup that stays open, and long lists get an accent-insensitive search
- **Names instead of codes**: country shows its flag and full name, and translation and subtitle languages are picked by name instead of typed as a code
- **A dial for lyrics timing**: the offset large, -/+10 ms buttons, a ±2 s slider and Reset
- **Vietnamese throughout**: the 119 strings of the fork's own features that were still English
- **Home's song shelves are found by shape, not title**: YouTube names the Quick picks shelf differently from load to load, so matching the title made its grid come and go. Now every all-songs shelf with 4 rows gets the grid, in every language

<br />

## 🎤 Lyrics

<table>
<tr>
<td width="38%" align="center"><img src="assets/lyrics-zh.jpg" width="300" alt="海屿你 by 马也Crabbit: each Chinese line with its pinyin and a Vietnamese translation underneath" /></td>
<td>

A Chinese song, read three ways: the original, its **pinyin** (which in my fork lights up word by word
with the singer), and a **Vietnamese translation** from my rewritten prompt, written to be sung rather than word-for-word.

*就像开败的花 浪也拍打着沙*<br />
*jiù xiàng kāi bài de huā làng yě pāi dǎ zhe shā*<br />
*Tựa đóa hoa tàn, sóng vỗ bờ cát*

</td>
</tr>
</table>

- **AI translation was silently broken**: the default Gemini model (`gemini-2.0-flash`) had been
  retired, so every request failed. Moved to `gemini-2.5-flash`, with a prompt asking for natural,
  singable Vietnamese lines in one consistent voice; translations are cached per prompt version, so
  old ones are redone once
- **Romanized readings** (pinyin and the like) light up **word by word** with the original line
- **Progressive blur** over the bottom third of the lyrics, clear toward the edge
- **Tap along**: the song restarts and each tap stamps the highlighted line, minus the lyrics offset
  and a 250 ms reaction time. Lines can be edited, added or deleted while listening; the result wins
  over every provider for that song
- **Fixed a Spotify matching bug** in `core`: the search compared milliseconds against seconds, so no
  track ever matched and the top hit was taken, usually the *original* song for a remix, with the
  original's timing. Lyrics and canvas now match within 5 s
- **"No lyrics" per song**, for songs every provider gets wrong. It syncs between devices, and my own timed lyrics still win over it
- A provider returning plain lyrics no longer ends the lookup: the chain keeps looking for a timed
  version first

<br />

## 🚙 Car mode

A per-device switch for the phone that lives in the car:

- **An offline library** that fills itself: liked songs plus a 10 GB pool of my top 500 and every
  song heard to 80%, seeded once from play history. Over budget, the least-played and longest-ago go
  first. Covers and lyrics download with each song
- **Whole-song preloads** and a 2 GB, 30-day cover cache for patchy signal on the road
- Launch doesn't wait for playback sync

And for weak networks generally, in `core`: Home's four requests now wait for the stored session to
reach the YouTube client instead of racing it; Home loads once per launch (it used to restart up to
five times) and shows each part as it arrives; the YouTube client retries on I/O errors; and the
player's cipher script is cached on disk.

<br />

## 📦 Shipping it to my own phones

- **`bao-` releases** on the fork: a script builds and publishes one, and **refuses uncommitted or
  unpushed work**, so the APK always matches its tag
- **One link that never goes stale**: every release carries the arm64 APK under a fixed name, so
  [the download button](https://github.com/baotrq/simpmusic-bao-showcase/releases/latest/download/SimpMusic-arm64-v8a.apk) always gets the newest
- **In-app updates**: *Check for new build* in Settings → About compares the build's baked-in commit time
  with the newest `bao-` release and hands the APK to the system installer. Nothing checks at launch, so
  startup doesn't spend a weak connection on it
- **One signing key on every machine**: the script refuses to publish without it, so any build can update any phone
- Versioned **2.5.0.x**: upstream's release plus a fork rebuild number, so it's always clear which
  upstream it tracks. The upstream update check still points at upstream's releases
- **Upstream 2.5.0 merged**, keeping what's mine where the two collided: my Home header and shelf order, and my
  Apple Music style player with upstream's like button added

<details>
<summary><b>An experiment I reverted: AutoMix</b></summary>
<br />

With crossfade on Auto, each time a radio track started I weighed the next five against it by
**BPM gap and Camelot-wheel key distance** (from Tidal metadata) and moved the best fit to play next.
I reverted it the same day; it's kept in the history as an experiment.

</details>

<br />

## 🗓️ Timeline

| Day | What landed |
| :--- | :--- |
| **Oct 12** | Decluttered the player for DeX; personal build identity (`.bao` package, own name) |
| **Oct 13** | Gestures and lyric browsing, the player growing out of the mini bar, carousel transitions, AI translation fix, progressive blur, trimmed Settings |
| **Oct 14** | 💡 **LED strip sync**, continue on the other phone, encrypted sign-in sync, in-app updates, wide-window bar, glass polish |
| **Oct 16** | Per-song lyrics, tap-along, merged song + video search; AutoMix tried and reverted |
| **Oct 17** | Car mode with the offline library; faster launch on weak networks |
| **Oct 31** | Two-cover crossfade, safer lyrics sync, "No lyrics" per song |
| **Nov 2** | Merged upstream 2.5.0 |
| **Nov 3** | Settings split into pages, style previews, Vietnamese for the fork's own features |
| **Nov 4** | Choice popups, country and language names, offset dial, Quick picks grid by shape |
| **Nov 6** | ⚡ New songs start about twice as fast |

<div align="center">

| 📝 39 commits | ➕ ~13.4k lines added | 📦 15 `bao-` releases |
| :---: | :---: | :---: |

</div>

<br />

<div align="center">

## 💖 Donate

If you enjoy Nhạc Nhẽo, a small donation helps me keep updating it.<br />
<sub>Nếu bạn thích Nhạc Nhẽo, một khoản ủng hộ nhỏ sẽ giúp mình tiếp tục cập nhật.</sub>

<br />

<img src="assets/donate-qr-clean.png" width="240" alt="Donation QR code for MoMo and Vietnamese banking apps" />

<br />
<br />

<sub>Scan with MoMo or a Vietnamese banking app · Quét bằng MoMo hoặc ứng dụng ngân hàng</sub>

</div>

<br />

## ⚖️ Miễn trừ trách nhiệm / Disclaimer

**Nhạc Nhẽo** là bản fork cá nhân, không chính thức, của [SimpMusic](https://github.com/maxrave-dev/SimpMusic) (maxrave-dev và cộng sự). Mình chủ yếu làm lại giao diện, và có sửa thêm một số phần như tốc độ mở bài, tải nhạc và nguồn lời bài hát. Cách app tìm và phát nhạc từ YouTube đến từ SimpMusic.

**Nhạc Nhẽo** is an unofficial, personal fork of [SimpMusic](https://github.com/maxrave-dev/SimpMusic) by maxrave-dev and contributors. Most of my work is the interface, and I also changed some other parts, such as how fast songs start, downloads and lyrics sources. The way the app finds and plays music from YouTube comes from SimpMusic.

- **Not affiliated:** this app is not affiliated with or endorsed by YouTube, Google, Apple, Spotify or the SimpMusic project. Trademarks belong to their owners.
- **No music on our servers:** this project does not host or upload audio or video. Music plays from YouTube's servers and belongs to its copyright owners. Songs you download, or that are cached while you listen, stay on your own device.
- **Donations:** the app is free and has no paid features. It asks for voluntary donations toward its development. A donation does not buy or grant any rights to music.
- **Support artists:** please consider YouTube Premium or buying music to support the artists you listen to.
- **Your responsibility:** the software is provided "AS IS", without warranty of any kind. Using a third-party client may go against the terms of the platforms it connects to. You are responsible for following those terms and the copyright law where you live.
- **Contact:** if you are a rights holder or have a legal concern, please [open an issue here](https://github.com/baotrq/simpmusic-bao-showcase/issues).

SimpMusic ©2023-2026 Tuan Minh Nguyen Duc (maxrave-dev) and contributors. Fork changes ©2026 baotrq. Licensed under GPL-3.0. Source: [app](https://github.com/baotrq/project-2b), [core](https://github.com/baotrq/core).

<br />

---

<div align="center">

Fork changes by **[Bảo Trương](https://github.com/baotrq)** · SimpMusic © [maxrave-dev](https://github.com/maxrave-dev/SimpMusic) and contributors, GPL-3.0

</div>
