Cloud Tutorial
==============

## Prerequisites
* A [GitHub](https://github.com/join) account
* Download [git](https://git-scm.herokuapp.com/downloads)
* [Node.js](https://nodejs.org/)
  * (Optional) Visual Studio [Node.js plugin](https://nodejstools.codeplex.com/)
* A Microsoft Azure account
  * Either (preferred): [Free Azure with MSDN Account](http://azure.microsoft.com/en-us/pricing/member-offers/msdn-benefits/)
  * Or: [Free Azure trial](http://azure.microsoft.com/en-us/pricing/free-trial/)
* Azure Command Line
  * [Cross-Platform](http://azure.microsoft.com/en-us/documentation/articles/xplat-cli/)
  * (Optional) [Powershell](http://azure.microsoft.com/en-us/documentation/articles/powershell-install-configure/)
* [Connect the CLI tools](http://azure.microsoft.com/en-us/documentation/articles/xplat-cli/#configure) to your Azure subscription
  * Download the publish settings for your account
  ```bash
  azure account download
  ```
  * Import the .publishsettings file by running the following command
  ```bash
  azure account import [path to .publishsettings file]
  ```