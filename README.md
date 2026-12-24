# MyWallet

**An independent Android crypto wallet project in early development.** This repository is the public project overview. It does not contain a production wallet, an APK, or a live swap service.

## What MyWallet is building

MyWallet is designed as a self-custodial wallet: the device controls the keys, and users review and approve each transaction before it is signed. Planned wallet features include address and balance views, same-chain transfers, and cross-chain swap quotes with a clearly labeled destination network and minimum receive amount.

| Area | Current status |
| --- | --- |
| Android wallet | Early development; no public release |
| Cross-chain swaps | Integration design and provider evaluation |
| Relay | Proposed for quote and status testing; not live or endorsed by Relay |

The initial integration will use test fixtures and isolated wallets. The project will not ask users to import a real wallet or send funds to try this preview. See the [integration notes](docs/CROSS_CHAIN.md) for the intended flow and release checks.

## 中文简介

MyWallet 是一个处于早期开发阶段的独立 Android 加密钱包项目，目标是让用户在本机管理密钥，并在确认后签名。计划提供地址和余额查看、同链转账，以及可核对目标网络和最低到账金额的跨链兑换。本仓库只公开项目说明，不提供 APK；Relay 处于接入评估阶段，尚未上线。

## Contributing / 参与贡献

[Repository layout / 目录说明（中文）](docs/DIRECTORY_STRUCTURE.md)

Before submitting changes, review the [project guidelines (中文)](docs/PROJECT_GUIDELINES.md) for documentation, testing, and review requirements.

提交改动前，请阅读[项目规范](docs/PROJECT_GUIDELINES.md)，了解文档维护、安全边界和提交前检查要求。

**Security:** Never share a private key, recovery phrase, or API key in a public issue, pull request, or chat.
