# Pix QR Code
[<img alt="PWA STUDIO READY" src="https://img.shields.io/badge/PWA%20STUDIO-READY-purple">](https://github.com/GabrielFNLima/pwastudio-magento2-pixqrcode)

This module is a payment method that generates a static QR Code with the order amount for the customer when completing the purchase.

I recommend consulting the [Manual of Standards for Pix Initiation (pt-br)](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Regulamento_Pix/II_ManualdePadroesparaIniciacaodoPix.pdf) for more information about the static QR Code.

>It's important to note that when using the static QR Code, the payment status is not automatically updated in the Magento store. Therefore, it's necessary for the customer to send the payment receipt to the seller, and the seller must manually update the order.

## Installation

### Via Composer

To install the Pix Qrcode module using Composer, follow these steps:

1 - Download the module using Composer. In the terminal, navigate to the root of your Magento project and execute the following command:

```bash
composer require gfnl/magento2-pixqrcode
```

This will download the Pix Qrcode module and its necessary dependencies.

2 - Enable the module by running the following commands in the root of your Magento project:

```bash
bin/magento module:enable GFNL_PixQrCode
```

```bash
bin/magento setup:upgrade
```

### Manual Installation

The module has a dependency on the [chillerlan/php-qrcode](https://github.com/chillerlan/php-qrcode) package.

To add this package to Magento manually, execute the following command:

```bash
composer require chillerlan/php-qrcode:4.4.1
```

Make sure you are running the command in the root directory of your Magento project.

After adding the dependency, follow the steps below to add the module manually:

1 - In the root directory of your Magento project, execute the following command to create the module directory:

```bash
mkdir -p app/code/GFNL/PixQrCode
```

2 - Download the latest available version of the module:

```bash
wget wget https://github.com/GabrielFNLima/magento2-pixqrcode/releases/latest/download/magento2-pixqrcode.zip -P app/code/GFNL/PixQrCode/
```

3 - Unzip the module and remove the .zip file:

```bash
unzip app/code/GFNL/PixQrCode/magento2-pixqrcode.zip -d app/code/GFNL/PixQrCode/
```

```bash
rm app/code/GFNL/PixQrCode/magento2-pixqrcode.zip
```

4 - Enable the module by running the following commands:

```bash
bin/magento module:enable GFNL_PixQrCode
```

```bash
bin/magento setup:upgrade
```

## PWA Studio

This module has an extension for PWA Studio (Venia). To learn more about how to install it, please visit the repository at [this link](https://github.com/GabrielFNLima/pwastudio-magento2-pixqrcode).

## Configuration

To access the configuration settings for the Pix payment method in Magento, 
go to ***Stores > Configuration > Sales > Payment Methods > Pix***

![config.png](https://github.com/GabrielFNLima/magento2-pixqrcode/raw/main/doc/images/config.png)
