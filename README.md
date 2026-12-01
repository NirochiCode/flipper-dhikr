<div align="center">

![Flipper Dhikr](assets/readme-banner.png)

**A lightweight, offline Tasbih counter for Flipper Zero.**

[Features](#-features) · [Installation](#-installation) · [Documentation](#-documentation)

</div>

## 📸 Preview

A quick look at Flipper Dhikr in action.

| Counting | Target Reached |
|:---:|:---:|
| ![Counter](screenshots/catalog/01-counter.png) | ![Target Reached](screenshots/catalog/02-target-reached.png) |
| **Dhikr Profiles** | **View Progress** |
| ![Dhikr Profiles](screenshots/catalog/03-dhikr-profiles.png) | ![View Progress](screenshots/catalog/05-view-progress.png) |

<p align="center">
  <a href="screenshots/">Explore more screenshots</a>
</p>

---

## ✨ Features

- 🎯 **Custom Targets** - Count to 33, 99, or set your own goal.
- 📿 **Dhikr Profiles** - Create and manage up to 16 individual profiles.
- 📊 **Progress Tracking** - Track your counts and completed sets for each profile.
- ↩️ **Undo & Reset** - Correct accidential counts or safely reset your progress.
- 🔔 **Custom Feedback** - Configure vibration and sound for counting and target completion.
- 💾 **Persistent Storage** - Your progress is automatically saved to the microSD card.

## 🌙 About the Project

Flipper Dhikr started with a simple problem in my daily routine.

I always carried my Flipper Zero with me. For shorter Dhikr sessions, I used my fingers to keep count, but for longer sessions of 100 repititions, I needed a seperate digital counter. Carrying both devices felt unnecessary.

So I looked for a Tasbih counter app for the Flipper Zero. I found a basic counter that could count from 0 to 9999, but it didn't support custom targets or track completed sets.

That's when I decided to build **Flipper Dhikr** - a simple, customizable counter that fits right into a device I already use every day.

Today, I use the app myself almost daily, whether during my personal prayers or when visiting the mosque for Firday prayers (Jumu'ah).

What started as a personal solution has become an open-source project that I hope others will find useful too.

## 📥 Installation

### 🐬 Flipper Apps Catalog (Recommended)

The easiest way to install Flipper Dhikr:

1. Open [Flipper Lab](https://lab.flipper.net/apps) or the Flipper moblie app.
2. Search for **Flipper Dhikr** in the Apps Catalog.
3. Select the app and click **Install**

That's it! You're ready to start counting. 📿

### Manual Installation

Using custom firmware or prefer installing manually?

1. Download the matching `.fap` file from the [latest GitHub release](https://github.com/NirochiCode/flipper-dhikr/releases/latest).
2. Rename the file to `flipper_dhikr.fap`.
3. Copy it to `SD Card/apps/Tools/` on your Flipper Zero.
4. Open **Apps -> Tools -> Flipper Dhikr**.

> **Note:** Make sure to download the version compatible with your firmware. The Momentum version has been tested on physical hardware.

## 📚 Documentation

Want to learn more about Flipper Dhikr?

- 📖 [User Guide](docs/USER_GUIDE.md) - Controls, profiles, settings and usage.
- 🛠️ [Development Guide](docs/DEVELOPMENT.md) - Building, testing and contributing.
- 📝 [Changelog](docs/CHANGELOG.md) - Updates and improvements.
- 🗺️ [Roadmap](docs/ROADMAP.md) - Planned features and future ideas.

## 📄 License

Flipper Dhikr is open source and available under the [MIT License](LICENSE).

Made with ❤️ by [NirochiCode](https://github.com/NirochiCode).