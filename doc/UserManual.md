# Bexio Order Importer – User Manual

Welcome to the **Bexio Order Importer** user manual. This document provides a comprehensive guide on how to configure, run, and utilize the application to automate your Excel order processing and import data directly into the Bexio ERP system.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Prerequisites & Installation](#2-prerequisites--installation)
3. [Configuration & Initial Setup](#3-configuration--initial-setup)
4. [Understanding the Excel Order Template](#4-understanding-the-excel-order-template)
5. [Step-by-Step Import Guide](#5-step-by-step-import-guide)
6. [Managing Profiles](#6-managing-profiles)
7. [Updating the Application](#7-updating-the-application)
8. [Troubleshooting & Support](#8-troubleshooting--support)

---

## 1. Introduction

The **Bexio Order Importer** is a tool designed to bridge the gap between traditional Excel-based order sheets (frequently used in wholesale, fashion, or retail distribution) and the Bexio REST API.

It parses complex spreadsheet files containing customer headers, order IDs, special discounts, and matrix-based size/quantity layouts, and automatically:

- Checks if the customer exists in Bexio (by email).
- Prompts you to confirm or create a new contact in Bexio.
- Generates a draft order with all mapped article positions.

---

## 2. Prerequisites & Installation

### System Requirements

- **Operating System**: Windows 10 or Windows 11 (64-bit).
- **Runtime**: .NET Runtime 10.0 (automatically managed or installed by the system).

### Installation via Installer

1. Download the latest `BexioOrderImportSetup.exe` from the **GitHub Releases** page.
2. Run the installer.
3. The installer operates as a low-privilege user install, meaning **no administrator rights (UAC prompt) are required**.
4. The application will install to your local user directory (`%LocalAppData%\Programs\BexioOrderImport`) and automatically create Start Menu and Desktop shortcuts.

---

## 3. Configuration & Initial Setup

When you first launch the application, you must configure the Bexio API connection and mapping parameters. Go to the **Settings** tab in the sidebar.

![Excel Template Coordinate Mapping](assets/excel_template_preview.png)
_(See section 4 below for mapping detailed coordinates matching the order sheet)_

### Bexio API Settings

1. **API-Token**: Paste your Bexio API Token here. To protect your credentials, this field automatically masks the token with dots (`••••••••`) when it loses focus. Clicking inside the field immediately shows the actual text for editing.
   - _How to get a token_: Log into your Bexio account under [https://developer.bexio.com](https://developer.bexio.com), navigate to **Personal Access Tokens** and create a new token.
2. **Revenue Account**: Only active bookkeeping accounts of type 1 are loaded dynamically from the Bexio API once the API connection is successful. The dropdown displays "AccountNo - Name" and uses the database **ID** as the selected identifier. This field remains disabled until connected. If options cannot be loaded, the field displays the last selected account ID.
3. **VAT Rate**: Only active VAT rates of type "sales_tax" or "not_taxable_turnover" are loaded dynamically from the Bexio API after a successful connection. Mapped using the database **ID** as the selected identifier. This field remains disabled until connected. If options cannot be loaded, the field displays the last selected tax ID.
4. **Payment Type**: The payment types are loaded from the Bexio API after a successful connection. The selected type is set on every order the import creates. The field is required: on first start nothing is selected and the import stays blocked until you choose a payment type. Settings saved by an older version keep payment type ID 1, which earlier versions always used. If options cannot be loaded, the field displays the last selected payment type ID.
5. **Season Code**: Enter an optional season prefix (e.g. `FS27`) used to prefix or filter article codes during Bexio article resolution. Spaces in the Bexio article code are ignored, so `NOOS 5440 Black` and `NOOS5440Black` both match.
6. **Position Text Template**: Define the template for the text written to Bexio order positions (default: `Color: {Color}, Size: {Size}`). Supported placeholders are `{Color}`, `{Size}`, `{ArticleNumber}`, `{ArticleName}`, `{BexioArticleName}`, and `{BexioArticleDescription}`. HTML formatting (e.g. `<strong>`, `<br />`) is fully supported by Bexio. You can configure this template within individual mapping profiles.

If you leave the Settings tab with unsaved changes, the application asks whether to **Save Changes**, **Discard Changes** or **Cancel** (stay on the Settings tab).

> [!NOTE]
> All configuration files are securely saved in your local user directory at `%LocalAppData%\BexioOrderImport\appsettings.json`. They remain fully preserved when the application updates itself to a newer version. If the file can't be read (eg. after editing it by hand), the application shows an error and copies it to `appsettings.invalid.json` in the same folder before the next save replaces it. A single profile with invalid settings is kept unchanged and shows an error when it is edited or used.

---

## 4. Understanding the Excel Order Template

Each profile uses one of three import formats:

- **Peakmile order form**: complex order forms with a size matrix, described below.
- **EAN list**: a simple list with EAN and quantity for one customer, see [EAN List Format](#ean-list-format).
- **SGD (Sports Group Denmark)**: a list with article number, color, size and quantity, see [SGD Format](#sgd-format-sports-group-denmark).

The Peakmile importer is built to parse complex order forms that list article rows horizontally but expand size quantities vertically (as a matrix).

### Example Sheet Coordinates

Below is a typical order template layout showing how the parser reads the metadata and positions:

![Excel Template Layout Preview](assets/excel_template_preview.png)

#### Mapped Excel Fields

- **Customer Header Metadata**:
  - **Customer / Company** [Cell `B4`]: Mapped customer company name.
  - **Street** [Cell `B5`]: Mapped customer street name.
  - **ZIP & City** [Cell `B6`]: Formatted as `[ZIP] [City]` (e.g., `7000 Chur`). The parser automatically splits this cell into separate postal code and city values.
  - **Email** [Cell `E5`]: Used to search for existing contacts in Bexio.
  - **Buyer Name** [Cell `E4`]: Mapped primary contact person.
  - **Order Number** [Cell `E6`]: Document number (`document_nr`) of an existing Bexio order (optional, e.g. `AU-00123`). If provided and valid, the importer searches for this order in Bexio and appends positions directly to it.
  - **Customer Number**: Contact number (`nr`) of an existing Bexio contact (optional, e.g. `10001`). If provided and valid, the importer searches for this contact by number and creates the order for them.
  - **Payment Terms** [Cell `A9`]: Plain text terms of payment.
  - **Discount %** [Cell `V12`]: The general discount rate applied to the whole order.
- **Size Matrix Mapping**:
  - **Start/End Row** [Rows `10` to `17`]: Coordinates defining where the size headers are declared.
  - **Category Column** [Column `4` / D]: Defines which category matches which size column.
  - **Start/End Size Column** [Columns `5` (E) to `18` (R)]: Tells the parser which range of columns holds size definitions (e.g., size `20`, `21`, `22`, etc.).
- **Data Row Mapping**:
  - **Start Row** [Row `18`]: Defines where the actual article lists begin.
  - **Article Number** [Column `1` / A]: Mapped product identifier (SKU).
  - **Article Name** [Column `2` / B]: Product description.
  - **Color** [Column `3` / C]: Product color.
  - **Category** [Column `4` / D]: Product category matching the matrix headers.
  - **UnitPrice (EP)** [Column `20` / T]: Individual wholesale price. A price written as text must not contain thousands separators: `12.50` (or `12,50` on Windows with a decimal comma) is read, a value like `1'250.00` stops the file with an error instead of importing a wrong price.

### EAN List Format

An EAN list has one article per row. Each customer has its own profile: the **customer number** (Bexio contact number `nr`) is set in the profile and is required. The columns and the first data row are set in the profile too; the defaults are:

| Column | Content | Notes |
|---|---|---|
| A | EAN | An EAN-13: 13 digits with a valid check digit. Excel drops the leading zeros of EANs stored as numbers, so shorter codes get them back: `826710896036` is read as `0826710896036`. An invalid EAN stops reading the file. |
| B | Quantity | Whole number. Rows with an empty quantity or a quantity of 0 or less are ignored. |
| C | Sales unit (VE) | Optional, only read if **Enable VE column** is checked in the profile. Pieces per sales unit as a whole number greater than 0; an empty cell counts as 1. Without the VE column every VE is 1. |
| D | External order number | Optional, see [External order number](#external-order-number-ean-list-and-sgd). |

Row 1 is the header; data starts in row 2.

During the import:

1. The customer is searched by the customer number of the profile. There is no search by email and no new customer is created.
2. Every import creates a new order for that customer. Positions are never added to an existing order.
3. Each EAN must match the **internal code** (`intern_code`) of exactly one Bexio article. All EANs are checked before anything is changed in Bexio: if an EAN matches no article or several articles, the import stops, lists every such EAN with its Excel row and creates no order.
4. Every row becomes its own position, also when an EAN appears several times. The imported quantity is **quantity × VE** (eg. 3 × VE 6 = 18 pieces). The price is the **sale price of the Bexio article**; prices in the Excel file are not read.
5. The position text comes from the **position text template** of the profile, by default `<strong>{BexioArticleName}</strong><br />{BexioArticleDescription}<br />{EAN}`. Placeholders are `{EAN}`, `{BexioArticleName}` and `{BexioArticleDescription}`. Existing profiles keep their saved template.

The preview before the import shows the customer number, every position with its Excel row, quantity and VE, the total pieces (quantity × VE) and the number of ignored rows. It warns if the customer number is missing. Article names and prices are only taken from Bexio during the import.

### SGD Format (Sports Group Denmark)

An SGD list has one article, color, size and season per row. One profile serves all customers: the **customer number is asked for when the import starts**, not stored in the profile. The columns and the first data row are set in the profile; the defaults are:

| Column | Content | Notes |
|---|---|---|
| A | Article number | Required in every row with a quantity. Numbers are read in full (eg. `230455`). |
| B | Article name | Shown in the preview and available as `{ArticleName}` in the position text. |
| C | Color | Required. It may start with a color code, eg. `1001 Black`; the code is ignored when the article is searched. |
| D | Size | Eg. `M` or `38`. May be empty for one-size articles. |
| E | Quantity | Whole number. Rows with an empty quantity or a quantity of 0 or less are ignored. |
| F | External order number | Optional, see [External order number](#external-order-number-ean-list-and-sgd). |
| G | Season | Required. The season as SGD names it, eg. `2026 Fall/Winter`; the profile maps it to a Bexio season code. |

Row 1 is the header; data starts in row 2. Example:

| Artikelnummer | Artikelname | Farbe | Grösse | Menge | | Saison |
|---|---|---|---|---|---|---|
| E231001 | Endurance Run Jacket | 1001 Black | S | 2 | | 2026 Fall/Winter |
| E231001 | Endurance Run Jacket | 1001 Black | M | 3 | | 2026 Fall/Winter |
| 230455 | Whistler Fleece | 3001 Red | L | 4 | | 2027 Spring/Summer |

The profile also sets:

- **Season mapping**: one row per SGD season with its Bexio season code, eg. `2026 Fall/Winter` → `HW26` and `2027 Spring/Summer` → `FS27`. Fill in both fields and click **+** to add a mapping, **✕** removes it. Upper/lower case and spaces around the season are ignored. A profile needs at least one mapping, and each SGD season can be mapped only once. The season code of each row finds its articles, see [Article lookup](#article-lookup-peakmile-and-sgd); SGD has no season fallback codes.
- When a file is loaded, every row with a quantity must have a season with a mapping. Otherwise the file is not loaded, and the message lists every season without mapping with its Excel rows, so all of them can be added to the profile at once. Rows with an empty quantity or a quantity of 0 are not checked. SGD profiles of earlier versions had one season code for the whole file; they have no mappings yet, so the first file lists the seasons to add.
- **Discount in %**: added as one discount position at the end of the order, with the **discount position text template** (placeholder `{DiscountInPercent}`). `0` adds no discount position. The file has no discount.
- **Position creation**: **Single position per size** creates one Bexio position per row. **Grouped position per article and color** creates one position per article number, color and season, with one size row per size from the **size row template** (eg. `2x Size S`, `3x Size M`); equal sizes are summed. The grouped position text template must contain `{SizesRows}`.
- **Order name template** (`{CustomerName}`, `{ExternalOrderNumber}`) and the **position text templates** with the placeholders `{Color}`, `{Size}` or `{SizesRows}`, `{ArticleNumber}`, `{ArticleName}`, `{BexioArticleName}` and `{BexioArticleDescription}`. As a file can have several seasons, the order name has no `{SeasonCode}`; a profile that still uses it can only be saved without it.

The price of each position is the **sale price of the Bexio article**. The preview shows the season codes of the file, the discount and every position with its Excel row, article, season code, color, size and quantity.

### External order number (EAN list and SGD)

The order number of the customer (eg. their purchase order number) can be read from a column of the file. Check **Enable external order number column** in the profile and set the column (default `D` for EAN lists, `F` for SGD lists).

- The first cell of the column that is not empty counts, from the first data row on.
- The preview shows it as **External Order Number** in the header, or `-` if the column is empty.
- The **order name template** can use it as `{ExternalOrderNumber}` (eg. `Order: {CustomerName} {ExternalOrderNumber}`). If the column is empty, the placeholder is replaced by nothing. It only sets the title of a new order; an existing SGD order keeps its title. The number is not written anywhere else in Bexio.
- A profile that uses `{ExternalOrderNumber}` in the order name can only be saved if the column is enabled.
- If the column contains different numbers, the file probably holds several orders. The preview shows a warning, and the import asks first: **Continue** imports the file with the first number, **Cancel** stops the import without changing Bexio.

### Article lookup (Peakmile and SGD)

Peakmile and SGD find a Bexio article by its **internal code** (`intern_code`): season code + article number + color. Spaces and upper/lower case are ignored, and the color counts with its color code and name, with its name only or with its code only. For season code `FS26`, article number `E183801` and color `1001 Black`, all these internal codes match:

`FS26E1838011001 Black`, `FS26E1838011001Black`, `FS26 E183801 1001 Black`, `FS26 E183801 1001Black`, `FS26E183801 Black`, `FS26E183801Black`, `FS26 E183801 Black`, `FS26 E183801Black`, `FS26E1838011001`, `FS26 E183801 1001`

- Peakmile uses the season code of the profile and tries it first, then each season fallback code (eg. `NOOS`) in order. SGD uses the season code mapped from the season of each row and has no fallback. With each code, the color with color code (`1001 Black`) comes first, then the color name (`Black`), then the color code (`1001`).
- If the file only has the color code (eg. `1001`, typical for SGD lists), the internal code may also have the color name after the code: `FS26E1838011001Black` or `FS26 E183801 1001 Black` match color `1001`. An internal code without the color name (`FS26E1838011001`) is still preferred.
- An article of another color or season is never taken instead. If several articles have the same internal code, the article is reported as *not unique*.
- The articles are loaded with one search per season code at the start of the import (for SGD per season code of the file), plus one search per article number that is not found there. The positions themselves cause no further requests to Bexio.

---

## 5. Step-by-Step Import Guide

### Step 1: Loading the Order Sheet

1. Navigate to the **Import** tab in the sidebar.
2. Select your Excel file (`.xlsx` or `.xlsm`; the old `.xls` format is not supported, save such files as `.xlsx` in Excel first) using one of two methods:
   - **Drag and Drop**: Drag the Excel sheet directly onto the dashed upload card.
   - **File Browser**: Click the upload card to open the Windows file explorer and select the file.
3. The application will display a rotating spinner while parsing.

### Step 2: Review Mapped Data & Preview

The preview depends on the format of the active profile. For Peakmile order forms:

1. The **Header Details** card displays the extracted customer metadata, Order Number / Customer Number (if provided), and payment conditions.
2. The **Positions preview grid** displays all parsed item rows. Only sizes with a quantity greater than zero will generate a row.
3. The totals below the grid show the quantity, gross amount, discount and net total.

### Step 3: Trigger the Import

1. Click **Import to Bexio** in the bottom right corner. A preview of the order data is shown.
2. **Confirm Upload**:
   - A confirmation dialog shows the number of positions and the file name and asks if you want to submit the order to Bexio.
   - Click **Yes** to proceed.
3. **Existing Order Flow (if Order Number provided)**:
   - The application searches for the existing order by `document_nr` in Bexio. If the order is not found, the import is aborted with an error.
   - The contact email associated with the existing order in Bexio is matched against the email in the Excel sheet.
   - **If emails match**: It proceeds to add the positions directly to that order.
   - **If emails mismatch**: A warning dialog pops up, prompting the user to either ignore the mismatch and proceed with importing positions, or abort the import.
4. **New Order Flow (if no Order Number provided)**:
   - If a Customer Number is provided, the application searches for the contact by `nr` in Bexio. If not provided, it searches for a contact matching the customer's email.
   - **If found**: It proceeds automatically using that contact's internal ID.
   - **If NOT found**: A dialog pops up showing the new customer details. You can review, correct errors (e.g., misspelled street names), and click **Create** to insert them directly into Bexio. If you click **Cancel**, the import is aborted and the file remains loaded in your view.
   - A new order is created in Bexio under the matched/created contact.
5. Once the target order is resolved (either existing or newly created), the positions are uploaded, a full-screen loading card covers the interface, and a success dialog displays the Bexio order number. Click the order number to open the order in Bexio.
6. **Errors after the order was resolved**: If the import fails while the positions are uploaded (eg. Bexio rejects a position), the error dialog links the order number to Bexio:
   - **New order**: The order was already created in Bexio. Delete it manually and import the file again.
   - **Existing order**: The order was partly filled. Remove the added positions manually.
   - **Updated SGD order**: Its previous positions were already deleted. Import the file again and choose **Update an existing order**; this replaces the positions again.

#### Missing articles

All formats search every article in Bexio before anything is changed. If some articles are not found (or are *not unique*), the dialog **… article(s) not found** lists them as a table with the Excel row, article number or EAN, color, season, size, quantity and reason:

- **Cancel**: The import stops and nothing is changed in Bexio. Add the articles in Bexio and import the file again.
- **Import anyway**: The order is created or filled with the found articles only; the missing positions are skipped. For an updated SGD order the dialog warns that its previous positions are deleted and the order then only contains the found articles.

After an import with skipped positions, the dialog **Import completed with missing articles** lists them again, so you can add them to the order in Bexio by hand. The table can be selected and copied; **Copy list** copies it with tabs, so it can be pasted into Excel as columns. The quantity of an EAN list is in pieces (quantity × VE), as in Bexio.

If no article of the file is found, the import is aborted with an error instead and nothing is changed in Bexio.

#### Importing an SGD list

An SGD import asks a few questions after you click **Import to Bexio**. **Cancel** in any of these dialogs stops the import without changing anything in Bexio.

1. **Customer**: Enter the Bexio customer number. If it is empty or not found in Bexio, the dialog asks again and shows why.
2. **Order**: Choose **Create a new order** or **Update an existing order**.
3. For an existing order, enter its **order number**, then confirm the warning with **Continue**: **all positions of that order are deleted in Bexio** and replaced by the positions of the file. This cannot be undone.
4. All articles are searched in Bexio before anything is changed. If articles are missing, you can cancel or import the found articles only (see [Missing articles](#missing-articles)); if you cancel, neither an order is created nor are positions deleted.
5. A new order is created for the customer, or the existing order is checked: it must belong to the entered customer number. Then the old positions are deleted (existing order only), the positions of the file are added and the discount position follows.

---

## 6. Managing Profiles

The application supports multiple **Excel Mapping Profiles**. Each profile has an **import format** (eg. *Peakmile order form*) and stores the settings of that format, such as cell and column coordinates. Profiles are managed on the **Settings** tab; the profile list shows the format of each profile.

The **Import formats** card on the **Settings** tab lists all formats installed in the application.

### Create a new profile

1. In the **Settings** tab, click **Create Profile**.
2. Enter a unique name for the new profile and choose its format.
3. Configure the settings of the format for your Excel template.
4. Save – the new profile is now available in the profile list.

> [!NOTE]
> The format of a profile can't be changed later. To use another format, create a new profile.

### Clone a profile

1. Select the profile you want to use as a base.
2. Click **Clone**.
3. Enter a name for the cloned profile. The clone keeps the format of the original.
4. Adjust only the settings that differ from the original.

### Edit a profile

1. Select the profile from the list.
2. Click **Edit** to open the profile editor dialog. The format is shown but can't be changed.
3. Modify the desired values. Invalid numbers (eg. a row of 0) are reported when saving.
4. Confirm with **Save**, or **Cancel** to discard all changes.

### Profile editor

The editor starts with the profile name and the format. Below follow the settings of the format, grouped in cards. All formats start with **Profile Information** and end with the order name and position text templates:

| Format | Cards and settings |
|---|---|
| Peakmile order form | **Profile Information**: worksheet index, season code, season fallback codes. **Header Coordinates (Cells)**: customer, address, email, buyer, payment terms, discount, optional order and customer number. **Size Matrix**: rows and columns of the size headers. **Article Grid Columns**: first data row and the article columns. **Text Templates & Formatting**. |
| EAN list | **Profile Information**: worksheet index, first data row, customer number (eg. `001234`; every import creates a new order for it). **Excel Columns**: EAN, quantity and the optional VE and external order number columns. **Texts & Templates**: order name and position text. |
| SGD (Sports Group Denmark) | **Profile Information**: worksheet index, first data row, discount in %. **Excel Columns**: article number, article name, color, size, quantity, the optional external order number column and the season column. **Season Mapping**: SGD season and Bexio season code per row. **Texts & Templates**: order name, position creation and position texts. |

The settings are described in [section 4](#4-understanding-the-excel-order-template).

### Set a profile as active

- Select the profile in the list and click **Set as active**.
- The active profile is highlighted and is used by the importer when loading Excel files.

### Sort profiles

1. In the **Settings** tab, drag a profile by the grip (⋮⋮) at the left of its row.
2. While you drag, the other profiles make room and a violet placeholder shows where the profile lands. Drop it there; press **Esc** to cancel.
3. Click **Save Settings** to keep the order.

The profile dropdown on the **Import** tab lists the profiles in the same order. With many profiles it scrolls.

### Profile Export / Import

- **Export**: Click **Export** to save all profiles to a portable JSON file. This is useful for backups or sharing configurations between machines.
- **Import**: Click **Import** and select a previously exported JSON file to load profiles into the application. Exports from older versions can still be imported.

> [!IMPORTANT]
> Each profile stores its import format. Versions 1.6.0 and older can't read settings or exports saved by a newer version. When the settings are saved for the first time after the update, the previous settings are copied once to `%LocalAppData%\BexioOrderImport\appsettings.v1.bak.json`.

> [!NOTE]
> The **Default** profile cannot be deleted. You can edit or clone it, but it will always remain available as a fallback.

---

## 7. Updating the Application

The application checks for updates automatically from its GitHub repository on every launch.

1. If a newer version is available, a colored **Update Banner** appears at the top of the interface:
   - _“An update to version v1.1.0 is available.”_
2. Click **Install Now**.
3. The app displays a progress bar while downloading the setup bundle to your temp folder.
4. The app will then run the installer silently in the background, close itself automatically to release file locks, update your installation, and restart. Your profile settings will remain untouched.

---

## 8. Troubleshooting & Support

### Common Issues

#### 1. Bexio Connection shows a Red Status Light

- **Check API Token**: Go to the **Settings** tab, click inside the token field to display it in plaintext, and verify that it matches your Bexio API Key exactly.
- **Firewall/Network**: Make sure your computer has an active internet connection and can reach `https://api.bexio.com`.
- **"Error searching …"** during an import: Bexio returned an error (eg. an expired token or a Bexio outage), so the customer, order or articles could not be searched. This is not a missing customer or article; check the token and try again later.

#### 2. The Excel Parsing Fails / throws a Coordinates Error

- **Verify Mapping**: Ensure the cell coordinates listed in your settings match your sheet exactly. Note that columns must be written as **numbers** (e.g., Column E is `5`, Column T is `20`) whereas individual header cells are written as standard **cell coordinates** (e.g., `B4`).
- **Sheet Index**: Ensure your Worksheet Index corresponds to the sheet containing the order (usually `1` for the first tab).

#### 3. Import fails / throws article-not-found error

- Peakmile and SGD imports search all articles before anything is changed in Bexio. If some articles are missing, you can cancel or import the found articles only (see [Missing articles](#missing-articles)). If no article is found, the message lists each missing article number with its color, and neither a customer, an order nor a position is created.
- Check the season code and the season fallback codes (Peakmile) or the season mapping (SGD) of the profile and the internal codes of the articles in Bexio (see [Article lookup](#article-lookup-peakmile-and-sgd)).
- **"not unique"**: several Bexio articles have the same internal code once spaces and case are ignored (eg. `FS26 E183801 Black` and `FS26E183801Black`). Remove or rename the duplicate in Bexio.

#### 4. EAN list import is cancelled or fails

- **"No customer number in the profile"**: The profile has no customer number. Open the profile and enter the Bexio contact number of the customer (profiles from earlier versions read it from the file and need it once).
- **"EAN … not found" / "not unique"**: The EAN must equal the internal code (`intern_code`) of exactly one article in Bexio, as a 13-digit EAN including leading zeros. Check the article in Bexio.
- **"Invalid quantity" / "Invalid sales unit (VE)" / "Invalid EAN"**: The message names the Excel row.

#### 5. SGD import fails

- **"… article(s) not found in Bexio"**: No article of the file was found. The message lists every missing article with its color, season code and Excel row. Check the season mapping of the profile and the internal codes (`{SeasonCode}{ArticleNumber}{Color}`) in Bexio. Nothing was changed in Bexio.
- **"The profile has no season mapping for these seasons"**: The file contains seasons that the profile does not map. The message lists them with their Excel rows. Add a mapping for each in the profile and load the file again.
- **"The season is missing in row …"**: A row with a quantity has no season. Fill in the season column of the named row.
- **"Customer number mismatch"**: The order number belongs to another customer than the entered customer number. Nothing was deleted.
- **"The article number / color is missing in row …"** or **"Invalid quantity"**: Fix the named Excel row and load the file again. Quantities must be whole numbers, VEs whole numbers greater than 0, EANs valid EAN-13 codes (13 digits, or fewer if only leading zeros are missing, with a correct check digit).
