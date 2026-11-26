# POE Wealth Overlay

**[English](README.md) | [한국어](README.ko.md)**

A free, open-source desktop wealth tracking overlay for Path of Exile 1 and Path of Exile 2.

POE Wealth Overlay helps players monitor their stash value, farming profits, and currency earned per hour without leaving the game.

The project is designed to provide a lightweight, customizable, and local-first experience without requiring a dedicated backend server.

> **Development Status**
>
> This project is currently under development.
> Official GGG OAuth API access has not yet been obtained.
> Path of Exile 2 stash tracking is subject to official API availability.

## Features

### Wealth Tracking

- Automatic stash value tracking
- Customizable stash tab selection
- Currency and tradable item valuation
- Divine Orb and Chaos Orb display options
- Market price integration with poe.ninja
- Local market price caching
- Manual item price overrides
- Configurable automatic and manual refresh modes

### Farming Analytics

- Farming profit tracking
- Currency earned per hour
- Farming cost and net profit calculations
- Separate tracking of farming profits and market price fluctuations
- Farming session start, pause, and stop
- Custom farming strategy names and notes
- Daily, weekly, and monthly statistics
- Farming strategy performance comparison
- Historical data export

### Desktop Overlay

- Lightweight and minimal interface
- Always-on-top overlay
- Transparent background
- Adjustable position, size, and opacity
- Overlay position and size locking
- Click-through mode
- Customizable global hotkeys
- Configurable information display

### Multi-Game Support

- Path of Exile 1
- Path of Exile 2 (subject to official API availability)
- Game selection through application settings
- Independent league, stash, price, and session data for each game
- English and Korean language support

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Desktop UI | PySide6 / Qt |
| Local Storage | SQLite / JSON |
| Authentication | OAuth 2.0 with PKCE |
| Account Data | Official GGG API |
| Market Data | poe.ninja |
| Distribution | Windows Executable (.exe) |
| Supported OS | Windows 10 / 11 |
| License | MIT |

## Privacy & Security

POE Wealth Overlay is designed with a local-first architecture.

- Personal account data is processed and stored locally on the user's computer.
- No dedicated application backend server is required for personal use.
- No collection or sale of personal information.
- No storage of Path of Exile account passwords.
- Authentication through official GGG OAuth.
- API requests respect applicable rate limits and usage policies.
- Users retain control over their locally stored data.

## Fair Play & Compliance

This project is designed to comply with Grinding Gear Games' Terms of Use and API policies.

The application will not perform:

- Game memory reading
- Packet interception
- DLL injection
- Gameplay automation
- Automated trading
- Game client modification
- Unauthorized API access

POE Wealth Overlay operates as an independent desktop application and is intended solely to display information and provide wealth tracking and farming analytics.

Data refresh intervals are subject to official API availability and rate limits.

## Development Roadmap

- [ ] Project architecture and local storage
- [ ] Desktop overlay and dashboard
- [ ] Market price integration
- [ ] Wealth valuation engine
- [ ] Farming profit calculation
- [ ] Farming session management
- [ ] Historical statistics and data export
- [ ] Customizable overlay and global hotkeys
- [ ] GGG OAuth integration
- [ ] Path of Exile 1 stash integration
- [ ] Path of Exile 2 stash integration, when officially supported
- [ ] English and Korean localization
- [ ] Windows executable release

## Installation

The application is currently under development.

Installation instructions and Windows executable releases will be available through GitHub Releases once the initial version is ready.

## Official Repository & Attribution

This is the official repository of POE Wealth Overlay.

Forks, modifications, and community contributions are welcome under the MIT License.

Please retain the original copyright and license notices when redistributing the software or substantial portions of its source code.

Attribution to the original project in derivative works is appreciated.

For security and authenticity, users are encouraged to download official releases directly from this repository.

The original developers are not responsible for unofficial forks, modified versions, or third-party distributions.

## Contributing

Community contributions are welcome.

You can contribute by:

- Reporting bugs
- Suggesting new features
- Improving documentation
- Contributing translations
- Submitting pull requests

## References & Inspiration

- [Wealthy Exile](https://wealthyexile.com/) — Wealth tracking
- [HS Tracker](https://github.com/Parazeya/hs-tracker) — Desktop overlay design
- [poe.ninja](https://poe.ninja/) — Market price data
- [Path of Exile Developer Documentation](https://www.pathofexile.com/developer/docs) — Official API documentation

## License

Copyright (c) 2026 POE Wealth Overlay Contributors.

This project is licensed under the [MIT License](LICENSE).

Third-party libraries, game assets, trademarks, and externally provided data remain subject to their respective licenses and usage policies. The MIT License does not grant additional rights to such materials.

## Disclaimer

POE Wealth Overlay is an independent, unofficial community project.

This project is not affiliated with, endorsed by, or sponsored by Grinding Gear Games.

Path of Exile, Path of Exile 2, and related game assets and trademarks belong to their respective owners.

The software is provided "as is", without warranty of any kind.

---

Made for the Path of Exile community.
