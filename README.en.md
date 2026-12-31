# SecLink Connector · Messaging inside your application

[Français](README.md) · [Product overview](https://aethrys.fr/products/seclink-connector.html) · [Share your use case](mailto:contact@aethrys.fr?subject=SecLink%20Connector)

**In development.** This repository describes the project. It is not a production service or an installable SDK.

A technician could ask a colleague a question from a work order without turning a chat reply into a change to the work order itself.

The host application authenticates users, authorizes access and selects the business context. The planned client handles messaging and local storage. Aethrys services manage licensing and help peers connect. If a direct route is unavailable, the UI should show that delivery is pending.

Target formats: JavaScript, React, Web Component, WordPress, PrestaShop, Electron, Windows .NET, React Native for Android and native Android (Kotlin/Java). These targets are not a certification of compatibility.

## Private testing

**31 December 2026 · private kit 22.1.** All nine modules passed extraction and integrity checks. WordPress and PrestaShop were also installed through their admin interfaces. The two users resumed their conversation after both pages reloaded, with the original history intact.

This is not a production certification. Read the [test results and limitations](VALIDATION.md#english) before planning a pilot.

[Integration checklist](INTEGRATION.md) · [Security](SECURITY.md)

Proprietary engine and operator tools are not distributed here.
