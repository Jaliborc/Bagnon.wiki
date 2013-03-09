## I cannot see the items at the bank or other characters!
* **Short answer**: make sure you have BagBrother enabled (comes packed with Bagnon).
* **Long answer**: BagBrother caches the items for offline view. Without it, Bagnon does not know what you have stored at your other characters or in the bank. If you cannot find it in the addons list, then something might have gone wrong with your installation. Try to uninstall and reinstall it **manually**.

## How do I deposit/withdraw items from the void storage?
1. Right click the items you want to move.
2. Click the button at the bottom right of the window to transfer them.

## How do I display tokens?
* **Short answer:** Install [Currency Tracker](http://www.wowinterface.com/downloads/info13001-CurrencyTracker.html)
* **Long answer:** In Bagnon's options menu, you need to have the option "Enable databroker frame" ticked. If that is enabled, you should see an area looking like "< >" on the lower end of the bag window, next to the money display. Those "< >" are arrows on which you can click to cycle through your Broker plugins, like CurrencyTracker.
    
    When you have no other plugins, CurrencyTracker should show right up, otherwise you'll have to click a few times until you see either your tracked currencies or just the text "CurrencyTracker". If the latter shows up, just click the text and mark your currencies you want to watch.

## How do I deposit items in the void storage?
1. Make sure you are at the void storage.
2. Right-click on the items from your inventory you want to deposit.
3. Click on the "Transfer" button at the lower right corner of the void storage window.
4. A confirmation popup will appear. Confirm your deposit.

## How do I disable Bagnon's guild bank or void storage?
1. Go to the character selection screen (the one that shows up after entering your account name and password or after logging out a character).
2. Click on the "Addons" button on the lower left corner of your screen.
3. Look for "Bagnon GuildBank" or "Bagnon VoidStorage" option and uncheck it

## How do I disable the item counts in tooltips?
1. Open the _Game Menu_ (press _esc_)
1. Go to the _Interface Options_ -> _Addons_ -> _Bagnon_ -> _General_
2. Look for an _Enable tooltip item count_ option and uncheck it

## What has happened to Bagnon Forever and Tooltips? Oh god!
* **Short answer:** _Forever_ has been replaced by BagBrother, while _Tooltips_ has been included in Bagnon itself.
* **Long answer:** Relax. No one has taken your precious features. Now Bagnon comes with BagBrother, a caching system shared with Combuctor, and supports other caching systems, such as [Armory](http://www.curse.com/addons/wow/armory) and [BagSync](http://www.curse.com/addons/wow/bagsync). A new option to enable the tooltip counts has been added to Bagnon's general configuration.

## The search syntax has stopped working!
The search syntax has changed recently. For instance, searching by level 30 should be written has `lvl:30` (or simply `30`), instead of `ilvl:30`. Details about the syntax can be found [here](https://github.com/Jaliborc/LibItemSearch-1.0/wiki/Search-Syntax).


## Items are disappearing when I put them in my bank/bags!
Make sure that you have not accidentally hidden a bag from within Bagnon's windows.

> ![A bag is hidden](https://github.com/tullamods/Bagnon/wiki/Images/bagnon_show_bags.png)

## I deleted a character, but his or her items are still showing up in Bagnon's listing.
Bagnon does not really know when you remove a character or transferred it to other server, so you need to delete that character's information manually.

To do so, open up a Bagnon frame, and click the player selector button (the icon in the top left of the window that matches your character race and gender). From there, you can select and delete information about any character that you're not currently logged onto.

> ![Click to remove the character data](https://github.com/tullamods/Bagnon/wiki/Images/bagnon_remove_character.png)

## Can you add tracking items in the mailbox?
We do not have no plans on implementing support. If you want that kind of information, you should probably check out an addon that stores more information about your characters, such as [Armory](http://www.wowinterface.com/downloads/info7952-Armory.html) or [Altoholic](http://www.wowinterface.com/downloads/info8533-Altoholic.html).

## Can you add item sorting?
We do not have plans on implementing item sorting. However, Bagnon works perfectly fine with other add ons such as [BankStack](http://www.wowinterface.com/downloads/info7761-BankStack.html).