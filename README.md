# Azure B2C Edit User Extensions

PowerShell script that shows the extension attributes of a user in Azure AD B2C and changes a single value.

> [!WARNING]
> **This script dates from March 2020 and is not actively maintained.** It uses the AzureAD PowerShell module, which Microsoft deprecated on 30 March 2024 and only promised to keep working until 30 March 2025. Treat the script as a template for your own version based on [Microsoft Graph PowerShell](https://learn.microsoft.com/powershell/microsoftgraph/overview).

*[Deutsche Fassung](#deutsch)*

## What it does

1. Lets you choose the B2C tenant from a list.
2. Searches for users by the beginning of their first name.
3. Shows all extension attributes of the selected user.
4. Asks for a new value and saves it.

## Requirements

- Windows PowerShell (the script uses Windows dialogs)
- The `AzureAD` module
- An account that may change users in the B2C tenant

## Usage

Enter your tenants in `$envarray` at the top of `Azure B2C Edit User Extentions.ps1`, then run the script. Try it on a test tenant first, because the new value is written without a further confirmation.

## Deutsch

PowerShell-Skript, das die Erweiterungsattribute eines Benutzers in Azure AD B2C anzeigt und einen einzelnen Wert ändert.

**Das Skript stammt von März 2020 und wird nicht aktiv gepflegt.** Es nutzt das PowerShell-Modul AzureAD. Microsoft hat dieses Modul am 30. März 2024 abgekündigt und seine Funktion nur bis zum 30. März 2025 zugesagt. Das Skript ist daher eher eine Vorlage für eine eigene Version mit [Microsoft Graph PowerShell](https://learn.microsoft.com/powershell/microsoftgraph/overview).

Trage deine Mandanten am Anfang des Skripts in `$envarray` ein. Probiere es zuerst mit einem Testmandanten aus, denn der neue Wert wird ohne weitere Rückfrage geschrieben.

## License

[GPL-3.0](LICENSE)
