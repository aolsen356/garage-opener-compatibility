# Garage door opener compatibility, by learn-button colour

**What works with my Chamberlain, LiftMaster, Craftsman, Genie or Guardian garage door opener?** Remotes, keypads, HomeLink and smart controllers (ratgdo, Konnected, Meross), checked against manufacturer and vendor pages. This includes **Security+ 3.0, the white learn button**, where ratgdo and Konnected controllers do not work and several older accessories are unconfirmed.

Every answer has a source and the date it was checked. "Unknown" is a published answer: it means no manufacturer statement was found, and it is not a hidden "no".

- 135 records, last checked **2026-12-08**
- Data: [`data/compatibility.json`](data/compatibility.json) · [`data/compatibility.csv`](data/compatibility.csv) (CC BY 4.0)
- Browsable version with exact part numbers: [openerfit.webcytz.com](https://openerfit.webcytz.com/)

## What this project is for

A garage door remote, keypad or smart controller that does not match your opener will not work, and the answer is scattered across manufacturer charts, product pages and vendor FAQs. This project collects those statements in one place, by learn-button colour, with the source and check date beside each answer. It covers openers identified by the five Chamberlain-family colours below (Chamberlain, LiftMaster and many Craftsman units). It also covers Genie (Intellicode and DIP switch) and Guardian openers. Overhead Door, Marantec and other opener brands are not covered yet.

## What is in this repository

| Path | Contents |
|---|---|
| `README.md` | The answers, readable on this page |
| [`data/`](data/) | The dataset as JSON and CSV |
| [`data-raw/`](data-raw/) | The same records grouped by publisher, plus [a list of every source page](data-raw/sources.csv) |

## Links to the site, and the `/go/` buy links

Links in this README go either to the cited source or to a page on [openerfit.webcytz.com](https://openerfit.webcytz.com/), the companion site run by this project. On the site, some parts have a "buy" button whose address starts with `/go/`, for example `/go/ch363`. That address redirects to an Amazon search for the part number using this project's affiliate tag, so the project may earn a commission on a qualifying purchase. The site counts those clicks. Answers marked unknown or does not work get no buy button, and you never need to use one to read an answer.

## Find your learn button

The learn button is on the motor unit, usually under the light cover. Go by its colour, not the year printed on the opener.

| Learn button | Technology | Frequency | Sold | Details |
|---|---|---|---|---|
| **White** | Security+ 3.0 (rolling code, Bluetooth) | Bluetooth | 2025–present | [White learn button](https://openerfit.webcytz.com/learn-button-white) |
| **Yellow** | Security+ 2.0 (rolling code) | 310 / 315 / 390 MHz | 2011–2025 | [Yellow learn button](https://openerfit.webcytz.com/learn-button-yellow) |
| **Purple / brown** | Security+ (rolling code) | 315 MHz | 2005–2014 | [Purple learn button](https://openerfit.webcytz.com/learn-button-purple) |
| **Red / orange** | Security+ (rolling code) | 390 MHz | 1997–2004 | [Red learn button](https://openerfit.webcytz.com/learn-button-red-orange) |
| **Green** | Billion Code | 390 MHz | 1993–1997 | [Green learn button](https://openerfit.webcytz.com/learn-button-green) |

Source: [Chamberlain Group support](https://support.chamberlaingroup.com/s/article/Determine-the-Color-of-the-Learn-Button-on-Your-Garage-Door-Opener), checked 2026-12-02.

## Common models and their learn button colours

Search this page for the model number on your remote or keypad. These are accessory models, not opener models. A colour is listed only where a source says the model works with it; a colour left out is not necessarily incompatible (see the matrix below). Some answers carry caveats, listed under "Answers by colour".

| Model | Type | Works with learn button colour |
|---|---|---|
| Chamberlain 853CB 3-button remote | Remote | [Green](https://openerfit.webcytz.com/learn-button-green) |
| Chamberlain 953CB 3-button remote | Remote | [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Chamberlain 953D 3-button remote | Remote | [Purple / brown](https://openerfit.webcytz.com/learn-button-purple) |
| Chamberlain 953ESTD 3-button remote | Remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow) |
| Chamberlain 953EV 3-button remote | Remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange), [Green](https://openerfit.webcytz.com/learn-button-green) |
| Chamberlain CH161 1-button Standard remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white) |
| Chamberlain CH163 3-button Standard remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white) |
| Chamberlain CH361 1-button MAX remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Chamberlain CH363 3-button remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Chamberlain CH382 2-button MAX remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster 373LM 3-button remote | Remote | [Purple / brown](https://openerfit.webcytz.com/learn-button-purple) |
| LiftMaster 891LM single-button remote | Remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow) |
| LiftMaster 893LM 3-button remote | Remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow) |
| LiftMaster 893MAX 3-button visor remote | Remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange), [Green](https://openerfit.webcytz.com/learn-button-green) |
| LiftMaster 973LM 3-button remote | Remote | [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster L932M 2-button MAX remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster L991S 1-button Standard remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white) |
| LiftMaster L993LT 3-button learning remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster L993M 3-button MAX remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster L993S 3-button Standard remote | Remote | [White](https://openerfit.webcytz.com/learn-button-white) |
| Chamberlain CH148 Standard keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white) |
| Chamberlain CH348 MAX keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Chamberlain CHU48 universal keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Chamberlain KLIK2U universal keypad | Keypad | [Green](https://openerfit.webcytz.com/learn-button-green) |
| Chamberlain myQ Smart Garage video keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster 387LM universal keypad | Keypad | [Green](https://openerfit.webcytz.com/learn-button-green) |
| LiftMaster 877LM keypad | Keypad | [Yellow](https://openerfit.webcytz.com/learn-button-yellow) |
| LiftMaster 877MAX wireless keypad | Keypad | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange), [Green](https://openerfit.webcytz.com/learn-button-green) |
| LiftMaster L979M MAX keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster L979S Standard keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white) |
| LiftMaster L979U universal keypad | Keypad | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Chamberlain CHU62 universal 2-button remote | Universal remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Genie 2-button universal remote | Universal remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| LiftMaster 374UT universal remote | Universal remote | [Green](https://openerfit.webcytz.com/learn-button-green) |
| LiftMaster 380UT universal remote | Universal remote | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange), [Green](https://openerfit.webcytz.com/learn-button-green) |
| LiftMaster L992U universal 2-button remote | Universal remote | [White](https://openerfit.webcytz.com/learn-button-white), [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| Konnected GDO blaQ smart controller | Smart controller | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |
| ratgdo smart controller | Smart controller | [Yellow](https://openerfit.webcytz.com/learn-button-yellow), [Purple / brown](https://openerfit.webcytz.com/learn-button-purple), [Red / orange](https://openerfit.webcytz.com/learn-button-red-orange) |

## Genie and Guardian openers

### Genie Intellicode: Genie Intellicode rolling code, 315 / 390 MHz

For Genie openers that use Intellicode. Genie lists a second Intellicode version for 2010–2011, and not every accessory page says which versions it covers, so check your opener manual.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Genie G1T-BX 1-button remote | ✅ Works | Genie states it is compatible with all Genie openers made since 1995 (Intellicode). | [store.geniecompany.com](https://store.geniecompany.com/pages/what-is-the-difference-between-genie-garage-door-opener-remotes), 2026-12-08 |
| Genie G3T-R 3-button remote | ✅ Works | Genie says it runs up to 3 openers made 1997 or later, or up to 2 openers made from 1995. | [store.geniecompany.com](https://store.geniecompany.com/blogs/genie-blog/garage-door-opener-remotes-a-buyer-s-guide-to-genie-remotes), 2026-12-08 |
| Genie GM3T-R GenieMaster 3-button remote | ✅ Works | Genie says it works with nearly all Genie openers, including Intellicode models; not every model is guaranteed. | [store.geniecompany.com](https://store.geniecompany.com/pages/what-is-the-difference-between-genie-garage-door-opener-remotes), 2026-12-08 |
| Genie 2-button universal remote | ✅ Works | Genie lists Intellicode I (1995 on) and Intellicode II (2010–2011) as supported. | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |
| Chamberlain CHU62 universal 2-button remote | ✅ Works | The product specifications list Genie IntelliCode on 315 and 390 MHz. | [chamberlain.com](https://www.chamberlain.com/universal-remote/p/CHU62), 2026-12-08 |
| LiftMaster L992U universal 2-button remote | ✅ Works | Chamberlain Group lists Genie 315/390 MHz Intellicode for its current universal remotes and keypads. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Chamberlain CHU48 universal keypad | ✅ Works | The product specifications list Genie IntelliCode on 315 and 390 MHz. | [chamberlain.com](https://www.chamberlain.com/universal-keypad/p/CHU48), 2026-12-08 |
| LiftMaster L979U universal keypad | ✅ Works | The product specifications list Genie IntelliCode on 315 and 390 MHz. | [liftmaster.com](https://www.liftmaster.com/liftmaster-keypad-universal/p/L979U), 2026-12-08 |
| LiftMaster 380UT universal remote (discontinued) | ✅ Works | Chamberlain Group lists Genie Intellicode for this discontinued remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| LiftMaster 374UT universal remote (discontinued) | ✅ Works | Chamberlain Group lists Genie Intellicode for this discontinued remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| LiftMaster 387LM universal keypad (discontinued) | ✅ Works | Chamberlain Group lists Genie Intellicode for this discontinued keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Konnected GDO blaQ smart controller | ❌ Does not work | Konnected says the blaQ only works with Security+ and Security+ 2.0 openers. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-08 |

On the site: [Genie Intellicode](https://openerfit.webcytz.com/genie-intellicode-opener)

### Genie DIP switch: 9 or 12 DIP switch fixed code, 390 MHz

For older Genie openers and receivers that are set with a row of 9 or 12 small switches. Several accessories listed here are discontinued.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Genie GM3T-R GenieMaster 3-button remote | ✅ Works | Genie says it works with 9 and 12 DIP switch models; its guide covers openers since 1993 that have safety sensors. | [store.geniecompany.com](https://store.geniecompany.com/pages/what-is-the-difference-between-genie-garage-door-opener-remotes), 2026-12-08 |
| LiftMaster 380UT universal remote (discontinued) | ✅ Works | Chamberlain Group lists Genie 9 and 12 DIP switch systems for this discontinued remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| LiftMaster 387LM universal keypad (discontinued) | ✅ Works | Chamberlain Group lists Genie 9 and 12 DIP switch systems for this discontinued keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Chamberlain KLIK2U universal keypad (discontinued) | ✅ Works | Chamberlain Group lists Genie 9 and 12 DIP switch systems for this discontinued keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Chamberlain CHU62 universal 2-button remote | ❓ Unknown | The Chamberlain Group list for current universal remotes names Genie Intellicode but says nothing about DIP switch systems. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| LiftMaster 374UT universal remote (discontinued) | ❌ Does not work | Chamberlain Group states that the MC100 and 374UT do not support DIP switches. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Konnected GDO blaQ smart controller | ❌ Does not work | Konnected says the blaQ only works with Security+ and Security+ 2.0 openers. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-08 |

On the site: [Genie DIP switch](https://openerfit.webcytz.com/genie-dip-switch-opener)

### Guardian: Fixed learn code, 303 MHz

For Guardian openers on 303 MHz. Check the frequency on your existing remote or opener label before buying.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Chamberlain CHU62 universal 2-button remote | ✅ Works | The product specifications list Guardian on 303 MHz. | [chamberlain.com](https://www.chamberlain.com/universal-remote/p/CHU62), 2026-12-08 |
| LiftMaster L992U universal 2-button remote | ✅ Works | Chamberlain Group lists Guardian on 303 MHz for its current universal remotes and keypads. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Chamberlain CHU48 universal keypad | ✅ Works | The product specifications list Guardian on 303 MHz. | [chamberlain.com](https://www.chamberlain.com/universal-keypad/p/CHU48), 2026-12-08 |
| LiftMaster L979U universal keypad | ✅ Works | The product specifications list Guardian on 303 MHz. | [liftmaster.com](https://www.liftmaster.com/liftmaster-keypad-universal/p/L979U), 2026-12-08 |
| Genie 2-button universal remote | ❓ Unknown | Genie lists Guardian 303 MHz as supported, but the same page also says the remote is not compatible with fixed code products. | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |
| LiftMaster 380UT universal remote (discontinued) | ❓ Unknown | Chamberlain Group names Guardian only for the KLIK5U in this product group, not for the 380UT. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-08 |
| Konnected GDO blaQ smart controller | ❌ Does not work | Konnected says the blaQ only works with Security+ and Security+ 2.0 openers. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-08 |

On the site: [Guardian](https://openerfit.webcytz.com/guardian-opener)

## The matrix

Learn-button colours only.

✅ Works · 🔌 Works with a bridge · ❓ Unknown · ❌ Does not work · blank = not checked

| Accessory | Type | White | Yellow | Purple | Red | Green |
|---|---|:-:|:-:|:-:|:-:|:-:|
| Chamberlain 853CB 3-button remote | Remote |  |  |  |  | ✅ |
| Chamberlain 953CB 3-button remote | Remote |  |  |  | ✅ |  |
| Chamberlain 953D 3-button remote | Remote |  |  | ✅ |  |  |
| Chamberlain 953ESTD 3-button remote | Remote |  | ✅ |  |  |  |
| Chamberlain 953EV 3-button remote | Remote |  | ✅ | ✅ | ✅ | ✅ |
| Chamberlain CH161 1-button Standard remote | Remote | ✅ |  |  |  |  |
| Chamberlain CH163 3-button Standard remote | Remote | ✅ |  |  |  |  |
| Chamberlain CH361 1-button MAX remote | Remote | ✅ | ✅ | ✅ | ✅ |  |
| Chamberlain CH363 3-button remote | Remote | ✅ | ✅ | ✅ | ✅ | ❓ |
| Chamberlain CH382 2-button MAX remote | Remote | ✅ | ✅ | ✅ | ✅ |  |
| LiftMaster 373LM 3-button remote | Remote |  |  | ✅ |  |  |
| LiftMaster 891LM single-button remote | Remote | ❓ | ✅ |  |  |  |
| LiftMaster 893LM 3-button remote | Remote |  | ✅ |  |  |  |
| LiftMaster 893MAX 3-button visor remote | Remote |  | ✅ | ✅ | ✅ | ✅ |
| LiftMaster 973LM 3-button remote | Remote |  |  |  | ✅ |  |
| LiftMaster L932M 2-button MAX remote | Remote | ✅ | ✅ | ✅ | ✅ |  |
| LiftMaster L991S 1-button Standard remote | Remote | ✅ |  |  |  |  |
| LiftMaster L993LT 3-button learning remote | Remote | ✅ | ✅ | ✅ | ✅ |  |
| LiftMaster L993M 3-button MAX remote | Remote | ✅ | ✅ | ✅ | ✅ |  |
| LiftMaster L993S 3-button Standard remote | Remote | ✅ |  |  |  |  |
| Chamberlain CH148 Standard keypad | Keypad | ✅ |  |  |  |  |
| Chamberlain CH348 MAX keypad | Keypad | ✅ | ✅ | ✅ | ✅ |  |
| Chamberlain CHU48 universal keypad | Keypad | ✅ | ✅ | ✅ | ✅ |  |
| Chamberlain KLIK2U universal keypad | Keypad |  |  |  |  | ✅ |
| Chamberlain myQ Smart Garage video keypad | Keypad | ✅ | ✅ | ✅ | ✅ |  |
| LiftMaster 387LM universal keypad | Keypad |  |  |  |  | ✅ |
| LiftMaster 877LM keypad | Keypad |  | ✅ |  |  |  |
| LiftMaster 877MAX wireless keypad | Keypad |  | ✅ | ✅ | ✅ | ✅ |
| LiftMaster L979M MAX keypad | Keypad | ✅ | ✅ | ✅ | ✅ |  |
| LiftMaster L979S Standard keypad | Keypad | ✅ |  |  |  |  |
| LiftMaster L979U universal keypad | Keypad | ✅ | ✅ | ✅ | ✅ |  |
| Chamberlain CHU62 universal 2-button remote | Universal remote | ✅ | ✅ | ✅ | ✅ | ❓ |
| Genie 2-button universal remote | Universal remote | ❌ | ✅ | ✅ | ✅ | ❓ |
| LiftMaster 374UT universal remote | Universal remote |  |  |  |  | ✅ |
| LiftMaster 380UT universal remote | Universal remote | ❓ | ✅ | ✅ | ✅ | ✅ |
| LiftMaster L992U universal 2-button remote | Universal remote | ✅ | ✅ | ✅ | ✅ | ❓ |
| HomeLink Compatibility Bridge (HOMELINK RPTRMC) | HomeLink | ❓ | 🔌 |  |  |  |
| HomeLink in the car | HomeLink | ✅ |  |  |  |  |
| Konnected GDO blaQ smart controller | Smart controller | ❌ | ✅ | ✅ | ✅ |  |
| Meross smart garage opener (remote or wall-control modification) | Smart controller | 🔌 |  |  |  |  |
| ratgdo smart controller | Smart controller | ❌ | ✅ | ✅ | ✅ | ❓ |

## Answers by colour, with sources

### White learn button: Security+ 3.0 (rolling code, Bluetooth)

Current generation. Chamberlain's support pages list which accessories are confirmed for white; they do not publish a statement that older remotes fail, so older accessories are shown as unknown rather than as incompatible.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Chamberlain CH363 3-button remote | ✅ Works | Chamberlain lists Security+ 3.0 (white button) first among the protocols this remote supports. | [chamberlain.com](https://www.chamberlain.com/3-button-remote/p/CH363), 2026-12-02 |
| Chamberlain CHU62 universal 2-button remote | ✅ Works | Listed by Chamberlain as supporting white learn buttons, alongside yellow, purple and red/orange. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L992U universal 2-button remote | ✅ Works | The LiftMaster twin of the CHU62; Chamberlain lists white among its supported learn-button colours. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| Chamberlain CHU48 universal keypad | ✅ Works | Chamberlain lists it alongside the CHU62/L992U with the same compatibility list, which includes white. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L979U universal keypad | ✅ Works | The LiftMaster twin of the CHU48 and on LiftMaster's white-button list. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| Chamberlain CH348 MAX keypad | ✅ Works | Listed on Chamberlain's white-button chart as a current keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| HomeLink in the car | ✅ Works | HomeLink says Security+ 3.0 openers must be programmed from the original handheld remote, not at the opener's learn button. | [support.homelink.com](https://support.homelink.com/hc/en-us/articles/55406681155227-How-do-I-program-my-HomeLink-to-my-Security-3-0-garage-door-opener), 2026-12-02 |
| Chamberlain CH361 1-button MAX remote | ✅ Works | Appears in the white-button section of Chamberlain's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| Chamberlain CH382 2-button MAX remote | ✅ Works | Appears in the white-button section of Chamberlain's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| Chamberlain CH163 3-button Standard remote | ✅ Works | Listed for white learn buttons on Chamberlain's chart; it is not listed under any other colour. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| Chamberlain CH161 1-button Standard remote | ✅ Works | Listed for white learn buttons on Chamberlain's chart; it is not listed under any other colour. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| Chamberlain CH148 Standard keypad | ✅ Works | Listed for white learn buttons on Chamberlain's chart; it is not listed under any other colour. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| LiftMaster L993M 3-button MAX remote | ✅ Works | Appears in the white-button section of LiftMaster's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L932M 2-button MAX remote | ✅ Works | Appears in the white-button section of LiftMaster's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L993S 3-button Standard remote | ✅ Works | Listed for white learn buttons on LiftMaster's chart; it is not listed under any other colour. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L991S 1-button Standard remote | ✅ Works | Listed for white learn buttons on LiftMaster's chart; it is not listed under any other colour. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L979M MAX keypad | ✅ Works | Appears in the white-button section of LiftMaster's remote chart as a current keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L979S Standard keypad | ✅ Works | Listed for white learn buttons on LiftMaster's chart; it is not listed under any other colour. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L993LT 3-button learning remote | ✅ Works | The LiftMaster product page lists the white (Security+ 3.0) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-3-button-security-3-0-learning-remote-control/p/L993LT), 2026-12-06 |
| Chamberlain myQ Smart Garage video keypad | ✅ Works | The Chamberlain product page lists the white (Security+ 3.0) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/smart-garage-video-keypad/p/MYQ-K40TXXW), 2026-12-06 |
| Meross smart garage opener (remote or wall-control modification) | 🔌 Works with a bridge | Not plug-and-play: Meross describes soldering wires to a door remote or wall control, which it then triggers; a sensor kit is also needed and some wall controls are not compatible. | [meross.com](https://www.meross.com/en-gc/FAQ/787.html), 2026-12-07 |
| LiftMaster 891LM single-button remote (older) | ❓ Unknown | Not on LiftMaster's white-button list (it is listed for yellow). The page does not say whether it fails outright, so we do not claim it either way. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 380UT universal remote (older, discontinued) | ❓ Unknown | Listed by LiftMaster for green, red/orange, purple and yellow but not white. No explicit incompatibility statement, so unknown. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| HomeLink Compatibility Bridge (HOMELINK RPTRMC) | ❓ Unknown | Chamberlain describes the bridge as for Security+ 2.0 yellow-antenna openers; no manufacturer page says what it does with white. | [chamberlain.com](https://www.chamberlain.com/homelink-compatibility-bridge/p/HOMELINK+RPTRMC), 2026-12-02 |
| ratgdo smart controller | ❌ Does not work | ratgdo's own FAQ states that Security+ 3.0 openers are not supported. | [ratcloud.llc](https://ratcloud.llc/pages/frequently-asked-questions), 2026-12-02 |
| Konnected GDO blaQ smart controller | ❌ Does not work | Konnected says it has no garage door product compatible with Security+ 3.0 openers. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-07 |
| Genie 2-button universal remote | ❌ Does not work | Genie says the remote will not work on rolling code specifications it does not list, and Security+ 3.0 is not listed. | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |

Part numbers and where to find them: [openerfit.webcytz.com/learn-button-white](https://openerfit.webcytz.com/learn-button-white)

### Yellow learn button: Security+ 2.0 (rolling code)

Chamberlain's identification page and remote charts give 2011–2022 for the standard yellow button, plus a 2022–2025 variant with a Step Saver Set Up label. Check the colour, not the year.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Chamberlain CH363 3-button remote | ✅ Works | Chamberlain lists both Security+ 2.0 315 MHz and 390 MHz (yellow button) among supported protocols. | [chamberlain.com](https://www.chamberlain.com/3-button-remote/p/CH363), 2026-12-02 |
| Chamberlain CHU62 universal 2-button remote | ✅ Works | Listed by Chamberlain for yellow learn buttons. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L992U universal 2-button remote | ✅ Works | The LiftMaster twin of the CHU62; yellow is on its supported list. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| Chamberlain CHU48 universal keypad | ✅ Works | Chamberlain states it shares the CHU62/L992U compatibility list, which includes yellow. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L979U universal keypad | ✅ Works | LiftMaster lists it for yellow-button openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 891LM single-button remote | ✅ Works | On LiftMaster's yellow-button compatibility list. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 380UT universal remote (discontinued) | ✅ Works | Still supported by Chamberlain for yellow; no longer manufactured, so stock may be old or secondhand. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| ratgdo smart controller | ✅ Works | ratgdo's FAQ lists Security+ 2.0 (yellow) as supported, with exceptions for certain wall-mounted jackshaft models. | [ratcloud.llc](https://ratcloud.llc/pages/frequently-asked-questions), 2026-12-02 |
| Chamberlain CH348 MAX keypad | ✅ Works | Appears in the yellow-button section of Chamberlain's remote chart as a current keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| Chamberlain CH361 1-button MAX remote | ✅ Works | Appears in the yellow-button section of Chamberlain's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| Chamberlain CH382 2-button MAX remote | ✅ Works | Appears in the yellow-button section of Chamberlain's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| LiftMaster L993M 3-button MAX remote | ✅ Works | Appears in the yellow-button section of LiftMaster's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L979M MAX keypad | ✅ Works | Appears in the yellow-button section of LiftMaster's remote chart as a current keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 893LM 3-button remote (discontinued) | ✅ Works | LiftMaster's older-remotes list marks it for yellow only; it is no longer manufactured but still supported. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 877LM keypad (discontinued) | ✅ Works | LiftMaster's older-keypads list marks it for yellow only; it is no longer manufactured but still supported. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster L932M 2-button MAX remote | ✅ Works | The LiftMaster product page lists the yellow (Security+ 2.0) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-2-button-keychain-remote/p/L932M), 2026-12-06 |
| LiftMaster L993LT 3-button learning remote | ✅ Works | The LiftMaster product page lists the yellow (Security+ 2.0) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-3-button-security-3-0-learning-remote-control/p/L993LT), 2026-12-06 |
| Chamberlain myQ Smart Garage video keypad | ✅ Works | The Chamberlain product page lists the yellow (Security+ 2.0) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/smart-garage-video-keypad/p/MYQ-K40TXXW), 2026-12-06 |
| LiftMaster 893MAX 3-button visor remote (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Chamberlain 953EV 3-button remote (discontinued) | ✅ Works | No longer made; Chamberlain's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-07 |
| LiftMaster 877MAX wireless keypad (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Chamberlain 953ESTD 3-button remote (discontinued) | ✅ Works | No longer made; Chamberlain's chart lists it for yellow only, unlike the similarly numbered 953EV. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-07 |
| Konnected GDO blaQ smart controller | ✅ Works | Konnected supports Security+ 2.0 over the wired serial terminal; it notes some openers sold in Australia, New Zealand and Europe lack that terminal. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-07 |
| Genie 2-button universal remote | ✅ Works | Genie lists yellow learn button Security+ 2.0 openers (2011 on, 390 MHz). | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |
| HomeLink Compatibility Bridge (HOMELINK RPTRMC) | 🔌 Works with a bridge | If in-car HomeLink cannot be programmed to a Security+ 2.0 opener (yellow button, yellow antenna, made after 2011), Chamberlain sells this bridge to convert the signal. | [chamberlain.com](https://www.chamberlain.com/homelink-compatibility-bridge/p/HOMELINK+RPTRMC), 2026-12-02 |

Part numbers and where to find them: [openerfit.webcytz.com/learn-button-yellow](https://openerfit.webcytz.com/learn-button-yellow)

### Purple / brown learn button: Security+ (rolling code)

Older Security+ generation on 315 MHz. Often looks faded or brown.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Chamberlain CH363 3-button remote | ✅ Works | Chamberlain lists Security+ 315 MHz (purple/brown button) among supported protocols. | [chamberlain.com](https://www.chamberlain.com/3-button-remote/p/CH363), 2026-12-02 |
| Chamberlain CHU62 universal 2-button remote | ✅ Works | Listed by Chamberlain for purple/brown learn buttons. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L992U universal 2-button remote | ✅ Works | The LiftMaster twin of the CHU62; purple/brown is on its supported list. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| Chamberlain CHU48 universal keypad | ✅ Works | Chamberlain states it shares the CHU62/L992U compatibility list, which includes purple/brown. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster 380UT universal remote (discontinued) | ✅ Works | On LiftMaster's purple list and still supported by Chamberlain; no longer manufactured. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| Chamberlain 953D 3-button remote (legacy) | ✅ Works | Chamberlain lists the 950D/953D/956D remotes for purple openers; they are no longer manufactured but still supported. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| ratgdo smart controller | ✅ Works | ratgdo supports both Security+ 1.0 and 2.0; its FAQ places purple under 1.0 in two places and 2.0 in one, so check the wiring guide for your model. | [ratcloud.llc](https://ratcloud.llc/pages/frequently-asked-questions), 2026-12-02 |
| Chamberlain CH348 MAX keypad | ✅ Works | Appears in the purple-button section of Chamberlain's remote chart as a current keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| LiftMaster L993M 3-button MAX remote | ✅ Works | Appears in the purple-button section of LiftMaster's remote chart as a current remote. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 373LM 3-button remote (discontinued) | ✅ Works | LiftMaster's older-remotes list marks it for purple only; it is no longer manufactured but still supported. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| Chamberlain CH361 1-button MAX remote | ✅ Works | The Chamberlain product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/1-button-remote/p/CH361), 2026-12-06 |
| Chamberlain CH382 2-button MAX remote | ✅ Works | The Chamberlain product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/keychain-remote/p/CH382), 2026-12-06 |
| LiftMaster L932M 2-button MAX remote | ✅ Works | The LiftMaster product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-2-button-keychain-remote/p/L932M), 2026-12-06 |
| LiftMaster L979M MAX keypad | ✅ Works | The LiftMaster product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-keypad/p/L979M), 2026-12-06 |
| LiftMaster L979U universal keypad | ✅ Works | The LiftMaster product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-keypad-universal/p/L979U), 2026-12-06 |
| LiftMaster L993LT 3-button learning remote | ✅ Works | The LiftMaster product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-3-button-security-3-0-learning-remote-control/p/L993LT), 2026-12-06 |
| Chamberlain myQ Smart Garage video keypad | ✅ Works | The Chamberlain product page lists the purple/brown (Security+, 315 MHz) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/smart-garage-video-keypad/p/MYQ-K40TXXW), 2026-12-06 |
| LiftMaster 893MAX 3-button visor remote (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Chamberlain 953EV 3-button remote (discontinued) | ✅ Works | No longer made; Chamberlain's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-07 |
| LiftMaster 877MAX wireless keypad (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Konnected GDO blaQ smart controller | ✅ Works | Konnected identifies this button colour as original Security+ and says the blaQ works with Security+ openers. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-07 |
| Genie 2-button universal remote | ✅ Works | Genie lists purple learn button Security+ openers (2006–2014, 315 MHz). | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |

Part numbers and where to find them: [openerfit.webcytz.com/learn-button-purple](https://openerfit.webcytz.com/learn-button-purple)

### Red / orange learn button: Security+ (rolling code)

Security+ on 390 MHz. Chamberlain's identification page gives 1997–2004; its remote chart gives 1997–2005.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Chamberlain CH363 3-button remote | ✅ Works | Chamberlain lists Security+ 390 MHz (red/orange button) among supported protocols. | [chamberlain.com](https://www.chamberlain.com/3-button-remote/p/CH363), 2026-12-02 |
| Chamberlain CHU62 universal 2-button remote | ✅ Works | Listed by Chamberlain for red/orange learn buttons. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L992U universal 2-button remote | ✅ Works | The LiftMaster twin of the CHU62; red/orange is on its supported list. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| Chamberlain CHU48 universal keypad | ✅ Works | Chamberlain states it shares the CHU62/L992U compatibility list, which includes red/orange. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster 380UT universal remote (discontinued) | ✅ Works | On LiftMaster's red/orange list and still supported by Chamberlain; no longer manufactured. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| Chamberlain 953CB 3-button remote (legacy) | ✅ Works | Chamberlain lists the 950CB/953CB/956CB remotes for red/orange openers; original accessories are no longer available. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| ratgdo smart controller | ✅ Works | ratgdo's FAQ associates red and orange with Security+ 1.0, which it supports; it flags some red variants, so check your model. | [ratcloud.llc](https://ratcloud.llc/pages/frequently-asked-questions), 2026-12-02 |
| Chamberlain CH348 MAX keypad | ✅ Works | Appears in the red/orange-button section of Chamberlain's remote chart as a current keypad. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| LiftMaster 973LM 3-button remote (discontinued) | ✅ Works | LiftMaster's older-remotes list marks it for red/orange only; it is no longer manufactured but still supported. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| Chamberlain CH361 1-button MAX remote | ✅ Works | The Chamberlain product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/1-button-remote/p/CH361), 2026-12-06 |
| Chamberlain CH382 2-button MAX remote | ✅ Works | The Chamberlain product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/keychain-remote/p/CH382), 2026-12-06 |
| LiftMaster L932M 2-button MAX remote | ✅ Works | The LiftMaster product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-2-button-keychain-remote/p/L932M), 2026-12-06 |
| LiftMaster L979M MAX keypad | ✅ Works | The LiftMaster product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-keypad/p/L979M), 2026-12-06 |
| LiftMaster L979U universal keypad | ✅ Works | The LiftMaster product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-keypad-universal/p/L979U), 2026-12-06 |
| LiftMaster L993M 3-button MAX remote | ✅ Works | The LiftMaster product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-3-button-remote/p/L993M), 2026-12-06 |
| LiftMaster L993LT 3-button learning remote | ✅ Works | The LiftMaster product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [liftmaster.com](https://www.liftmaster.com/liftmaster-3-button-security-3-0-learning-remote-control/p/L993LT), 2026-12-06 |
| Chamberlain myQ Smart Garage video keypad | ✅ Works | The Chamberlain product page lists the red/orange (Security+, 390 MHz) learn-button protocol in this model's specifications. | [chamberlain.com](https://www.chamberlain.com/smart-garage-video-keypad/p/MYQ-K40TXXW), 2026-12-06 |
| LiftMaster 893MAX 3-button visor remote (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Chamberlain 953EV 3-button remote (discontinued) | ✅ Works | No longer made; Chamberlain's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-07 |
| LiftMaster 877MAX wireless keypad (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Konnected GDO blaQ smart controller | ✅ Works | Konnected identifies this button colour as original Security+ and says the blaQ works with Security+ openers. | [support.konnected.io](https://support.konnected.io/what-garage-doors-does-your-garage-door-opener-work-with), 2026-12-07 |
| Genie 2-button universal remote | ✅ Works | Genie lists orange/red learn button Security+ openers (1996–2005, 390 MHz). | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |

Part numbers and where to find them: [openerfit.webcytz.com/learn-button-red-orange](https://openerfit.webcytz.com/learn-button-red-orange)

### Green learn button: Billion Code

Billion Code, not Security+. Original accessories are no longer made, per Chamberlain. Its identification page gives 1993–1997; its remote charts give 1994–1997.

| Accessory | Verdict | Details | Source |
|---|---|---|---|
| Chamberlain 853CB 3-button remote (legacy) | ✅ Works | Chamberlain lists the 850CB/853CB/856CB remotes for green openers; original accessories are no longer available, so expect secondhand stock. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| LiftMaster 380UT universal remote (discontinued) | ✅ Works | Chamberlain's universal-remote page lists green among supported colours; no longer manufactured. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster 374UT universal remote (discontinued) | ✅ Works | Listed for green, red/orange, purple and yellow; it does not support DIP switches. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| Chamberlain KLIK2U universal keypad (discontinued) | ✅ Works | Chamberlain's older-keypads list marks it for green as well as red/orange, purple and yellow; it is no longer manufactured. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-02 |
| LiftMaster 387LM universal keypad (discontinued) | ✅ Works | LiftMaster's older-keypads list marks it for green as well as red/orange, purple and yellow; it is no longer manufactured. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-02 |
| LiftMaster 893MAX 3-button visor remote (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Chamberlain 953EV 3-button remote (discontinued) | ✅ Works | No longer made; Chamberlain's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Chamberlain-Remote-Compatibility-1484145517828), 2026-12-07 |
| LiftMaster 877MAX wireless keypad (discontinued) | ✅ Works | No longer made; LiftMaster's chart lists it for yellow, purple, red/orange and green openers. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/LiftMaster-Remote-Compatibility), 2026-12-07 |
| Chamberlain CHU62 universal 2-button remote | ❓ Unknown | Conflict: Chamberlain's remote chart lists it for green, but its universal-remote page lists white, yellow, purple and red/orange only. Not published as working. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| LiftMaster L992U universal 2-button remote | ❓ Unknown | Conflict: LiftMaster's chart lists it for green, but Chamberlain's universal-remote page omits green. Not published as working. | [support.chamberlaingroup.com](https://support.chamberlaingroup.com/s/article/Currently-supported-Chamberlain-and-LiftMaster-universal-remotes-1484145641944), 2026-12-02 |
| Chamberlain CH363 3-button remote | ❓ Unknown | Chamberlain says the CH363 works with openers made after 1997; green openers are 1993–1997 and green is not among its listed protocols. No explicit statement for green. | [chamberlain.com](https://www.chamberlain.com/3-button-remote/p/CH363), 2026-12-02 |
| ratgdo smart controller | ❓ Unknown | ratgdo's FAQ does not mention green or Billion Code, so we do not claim support. | [ratcloud.llc](https://ratcloud.llc/pages/frequently-asked-questions), 2026-12-02 |
| Genie 2-button universal remote | ❓ Unknown | Genie lists green learn button Billion Code openers, but the same page also says the remote is not compatible with fixed code products. | [geniecompany.com](https://www.geniecompany.com/universal-two-button-remote/garage-door-opener-control), 2026-12-08 |

Part numbers and where to find them: [openerfit.webcytz.com/learn-button-green](https://openerfit.webcytz.com/learn-button-green)

## Using the data

`data/compatibility.json` holds three keys: `colors` (one entry per learn-button generation), `brands` (Genie and Guardian groups) and `records`. Each record:

| Field | Meaning |
|---|---|
| `opener` | Learn-button colour or brand group: `white`, `yellow`, `purple`, `red-orange`, `green`, `genie-intellicode`, `genie-dip-switch`, `guardian` |
| `accessory` | Product name |
| `part` | Part number the site offers a buy link for, or `null` when there is none |
| `accessory_type` | `remote`, `keypad`, `universal-remote`, `homelink`, `smart-controller` |
| `status` | `works`, `works-with-bridge`, `unknown`, `does-not-work` |
| `detail` | One sentence, in our own words, including any caveat |
| `source_url` | The manufacturer document, manual or vendor FAQ behind the claim |
| `verified_on` | Date the source was last read |

The CSV has the same records, one per line.

## Home Assistant and myQ

[ratgdo's FAQ](https://ratcloud.llc/pages/frequently-asked-questions) (read 2026-12-03) says Home Assistant can bridge ratgdo's local control to cloud services, and that myQ continues to function with ratgdo. The same FAQ says Security+ 3.0 (white learn button) openers are not supported, so check your learn-button colour first.

## Corrections

If a record is wrong or out of date, open an issue with a link to a manufacturer or vendor page that says so. Forum posts are useful leads but are not accepted as the source for a record.

## Licence and disclosure

Data and text are licensed [CC BY 4.0](LICENSE). Product names belong to their owners; this project is not affiliated with Chamberlain Group, LiftMaster, Craftsman, Genie, Guardian, HomeLink, ratgdo, Konnected or Meross.

This repository contains no affiliate links. The linked site, openerfit.webcytz.com, uses Amazon affiliate links on its "buy" buttons and says so on every page.
