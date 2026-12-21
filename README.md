# Home Taste Foods POS (Render + Supabase)

## Deploy
1. Supabase: copy the **Session pooler** connection string.
2. Render: New -> Blueprint from your GitHub repo. Set `DATABASE_URL`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`.
3. Tables are created and updated automatically on every start.

## Everything is managed from the admin screens
- **Settings**: logo, business name, address, phones, MTN / Airtel merchant codes, take-away packing fee (per plate).
- **Menu**: categories (add / remove / photo) and items (photo, price, category).
- **My profile**: photo, name, password (staff and customers).

Customers use the home page `/`; staff sign in at `/staff` (there is no staff link on the customer site, so share the `/staff` address with your team). Staff: new online orders pulse on the Orders page with a sound.

## 48mm thermal printer
Print dialog: choose the thermal printer, paper 48mm, Margins None, Scale 100%, Headers/footers off.

## Availability and order tracking
- **Availability** page (admin): switch items on/off and set plates left. Plates drop automatically as orders come in; at 0 the item shows Sold out. Settings lets you hide sold-out items instead.
- **Orders**: tap Received / Preparing / Ready / On the way / Done. Customers see a live tracker and get a pop-up when the stage changes.

## Order alerts on phones
1. Open the staff app on your phone (use https), sign in, open the menu and tap **Enable order alerts**. Allow notifications.
2. When a customer orders, every phone with alerts on gets a notification, repeated for about one minute until the order is accepted.
3. With the app open, a loud alarm rings for one minute with **Accept order** and **Silence** buttons.
4. iPhone: first add the app to the Home Screen (Share > Add to Home Screen), then enable alerts.

## Install as an app
Both the staff app (`/staff`) and the customer app (`/`) can be installed: tap **Install app** in the menu, or use the browser's Add to Home screen.

## Special offers and packing
- **Special offers** (admin): pick an item, a discount %, optional dates and weekdays. Prices update everywhere automatically.
- **Menu**: each item has a "Charge packing fee" switch. Soda, juice and water are switched off automatically.

## Mobile money fee and packing
- Payments by MTN or Airtel add a fee per order (default UGX 1,000, change it in Settings) to cover withdrawal charges. Cash has no fee.
- Soda, juice, tea and water have no packing fee (you can switch this per item in Menu).

## Fees
- **Mobile Money fee** (Settings): UGX 1000 per order paid by MTN or Airtel, to cover withdrawal charges.
- Packing is not charged on soda, juice, tea or water.

## Excel sales report
Reports page (admin): pick dates and tap **Download Excel report**. The file has Summary, Orders, Items sold, Top items and Daily sales sheets (Kampala time).

## Logo and icons
The default logo and app icons come from `public/logo-full.png`, `public/logo-mark.png`, `public/icon-192.png`, `public/icon-512.png` and `public/favicon.ico`. A logo uploaded under Settings overrides the in-app logo.

## Pickup, delivery and contact
- **Take away** now asks for **Self pickup** or **Delivery**. Delivery adds the delivery fee (Settings, default UGX 2000) and needs an address; staff see the customer phone, address and instructions on the order, with **Copy for rider** and **Send to rider** (WhatsApp) buttons.
- Rolex is not charged packing (already included). Soda, juice, tea and water are also free of packing.
- **Contact us** page for customers: call, WhatsApp, email, Facebook, Instagram, map and a built-in **live chat**. Staff reply under **Messages** and get a phone alert for new messages.
- Set the email, WhatsApp number, social links and the year started in **Settings**. They appear in the footer on every customer page.
- The Excel report's **Orders** sheet now lists the items ordered, delivery details and fees; **Items sold** includes customer name and phone.

## Riders
- **Riders** page (admin): register riders (name, phone, login email, password). Riders sign in at `/staff` and only see their own dashboard.
- On a delivery order, staff pick a rider and tap **Assign**; the rider gets a phone alert.
- The rider sees the customer's phone, address, instructions and a map link, taps **Pick up**, then **Delivered and cash collected** (cash orders). Cash is tracked per rider.
- When a rider hands over the money, the admin taps **I received ...** on the Riders page to settle it. The Excel report shows the rider and cash collected on each order.
- Customers see their rider's name and a call button while the order is on the way.

## Waitress role and saved carts
- **Staff page**: add a staff member with the role **Waitress**. Waitresses see only **New order** (dine-in only) and **Orders** (accept orders, move them along, assign riders, record payment). They cannot cancel orders or open Menu, Reports, Settings, Staff, Customers, Riders or Messages. They still get new-order alerts.
- Carts are saved on the device, so refreshing the page no longer empties the cart (customers and staff).
- The menu has no "All" tab: customers see one category at a time, and searching looks across every category.

## Local foods with sides, and side-item packing
- **Menu** (admin): switch **Served with sides (local food)** on for each sauce or local item. Items in categories whose name contains "local" are switched on automatically.
- **Settings**: the list of sides is editable (default Rice, Posho, Matooke, Pumpkin). Customers and staff tick one or more sides, or "Sauce only". Different plates can have different sides: add the item again with other sides.
- Sides appear on the cart, order cards, rider screen, receipt and the Excel report.
- **Packing per category**: each category has a **Packing fee** box on the Menu page (blank uses the default UGX 1000). Categories with "side" in the name were set to UGX 500 automatically.

## Delivery location (map pin)
- At checkout, **Delivery** now shows a map: tap **Use my current location**, search an area or landmark, or tap/drag the pin. The address is filled in from the pin and can still be edited.
- Staff and riders see **Open pin in Google Maps** / **Navigate** on delivery orders, and the Excel report has a **Map link** column.
- By default the picker uses OpenStreetMap (free, no key). To use Google Maps instead, create a Google Maps API key (Maps JavaScript API + Geocoding API, restricted to your website) and paste it in **Settings > Google Maps API key**.

## Customer layout
- Bottom menu on phones and tablets: Home, My orders, Profile and Cart (lower right). Contact us is the chat icon at the top and on the Profile page.
- The menu shows 6 categories with **View more**. The customer footer was removed.

## Options (scoops, sugar), availability groups, popular strip, live rider tracking
- **Menu > each item > Options**: set a label (e.g. Scoops, Spoons of sugar), smallest and largest number, starting number, how many are included free and the price per extra unit. Presets for ice cream and tea fill it in. Ice cream and tean itemes were set up automatically with no extra charge; set a price per extra scoop if you want one.
- **Availability** is grouped by category: turn a whole category on or off, or tick several items and use Turn off / Turn on selected. Waitresses and cashiers can use Availability too.
- The customer menu has a **Popular right now** strip (most ordered in the last 30 days) that scrolls sideways.
- **Live rider tracking**: when a rider taps Pick up and start delivery, their phone shares its location every few seconds while the app is open. Staff tap **Track** on the order to see the customer pin, the rider and the route so far, with distance and an estimated arrival. Riders should keep the app open and allow location.

## Going live, order cleanup and passwords
- **Test mode**: until you go live, staff see a yellow TEST MODE bar. In **Settings > Go live** (admin) type DELETE to clear all practice orders and restart order numbers at 1. You can also clear chat messages, test customer accounts and plate counts. Menu, categories, staff, riders and settings are kept.
- **Orders**: Cancel (any order that is not cancelled yet; stock is returned) for admin and cashier. **Delete** (admin only) removes an order permanently. A Cancelled tab lists cancelled orders.
- **Passwords**: admin can reset a customer's password on the Customers page, and a staff member's or rider's password on the Staff and Riders pages. Pick a new one or tap Generate, then tell the person.
- **Call links**: phone numbers in any format (0750..., +256..., with spaces) open the phone dialer, and each call card has a Copy button for browsers that cannot dial.
- **Availability** groups are collapsed; tap a group to open it (one at a time).

## Cancelling, delivery distance, receipts, reports and more
- **Customers can cancel** their own order from My orders until the kitchen starts preparing it (not once paid or in preparation). Staff get a notification.
- **Staff cancel and delete need authorization**: set a **Cancellation PIN** in Settings. Cancel and Delete ask for the PIN (the admin can also use their password). The cancelled order records who cancelled it and why.
- **Delivery fee by distance**: base fare for the first km (default UGX 2000 for 3 km), then a price per extra km, with the distance rounded up (3.2 km counts as 4 km). Set the **restaurant location** (use your phone's location while at the restaurant), the per-km price and the road factor in Settings. Customers must drop a map pin on delivery orders; at the till, staff can type the distance.
- **Mobile Money**: the checkout has a **Dial to pay** button that opens the phone dialer with the merchant code and amount. The dial strings can be edited in Settings.
- **Receipts** print automatically when an order is accepted (Start preparing or the Accept button). Turn it off in Settings. For silent printing to a thermal printer, open Chrome with kiosk printing enabled.
- **Reports**: choose Today, 7 days or This month; the chosen button turns orange and every figure follows it.
- **Customer menu**: all categories sit in one scrolling strip, the items are listed in sections, tapping a category scrolls to it, and a compact category bar sticks to the top while scrolling. Press and hold an item, then drag it onto the cart.
- **Discounts**: on each item in Menu, set a percentage and choose whether to show it to customers.

## Customer site
- Customers can browse and fill the cart without an account. They sign in (or register) only at checkout; **My orders** and **Profile** also ask them to sign in.
- Sign in works with `07...` or `+256...` numbers, whichever way the customer registered.
- Home shows every category as a card, then all items. Tapping a category opens its own page with a scrollable category bar on top.
- Orders can carry a **comment**. It shows on the order, the receipt and the rider's screen.
- Local foods: **All foods** ticks every side.

## Cancellation, payment and money
- Customers and staff choose a reason from a short list when cancelling (edit the list in **Settings**). Reports show how many orders were cancelled and why.
- Admin can change a paid order's payment method between Cash, MTN and Airtel (the mobile money fee is added or removed automatically). Orders where a rider collected cash cannot be changed.
- **Expenses** (admin): record money spent. Reports show expenses and **net profit** (sales minus expenses), and the Excel report has an Expenses sheet and a Cancelled-by-reason section.

## Latest changes
- **Home page** (Glovo style): delivery-location pill, search, coloured category tiles, a swipeable Special offers banner row, then a row for every category with "See all". Tapping a category opens its own page.
- **Sides with headings:** in Settings, write sides as groups, e.g. `Starches: Rice, Posho, Matooke; Vegetables: Pumpkin, Cabbage`. Customers see a bold subheading per group, and All foods ticks every side. A plain list like `Rice, Posho` still works.
- **Admin can add a new side** straight from the sides list on any item (Add new item box, optional group). It is saved to Settings immediately.
- **Reject order:** the new-order alarm now has Reject order instead of Silence. The staff member picks a reason (edit the list in Settings); the customer is told and sees it on their order. An order that has already been accepted cannot be rejected.
- **Deleted orders can be restored:** Orders has a Deleted tab (admin only) with a Restore button. Restoring brings back the same order number, items and totals and re-deducts stock. Deleting still needs the cancellation PIN.
- **Reports and Expenses** have a **Yesterday** range.

## Items, descriptions and sides
- The menu now says **items** everywhere (not dishes), because it covers tea, water, sodas and other drinks as well as food. Quantities no longer say "plates".
- **Description:** every item has a description box in Menu (and when adding an item). Customers see it on the item and under its name, and can search by ingredient. Menu shows how many items still need one.
- **Sides are part of a meal:** the picker says "Comes with your meal", sides are never charged or counted as separate meals, and orders read "Pilau with Rice, Posho". Items are never hidden by name; tick Side only on an item in Menu to keep it off the customers' menu.
- The group headings (Starches, Vegetables...) are centred and bold.

## Side dish dropdown
- On local foods the item sheet has **All foods** and a **Side dish** button side by side. Tapping Side dish opens a dropdown of the available side dishes; customers can pick any number. They are optional and part of the meal (no extra charge).
- Set the list in **Settings, Side dishes** (comma separated, e.g. `Beans, Greens, G-nut sauce`), or as admin tap Side dish on any local food and use **Add a side dish**. If the list is empty, customers don't see the button.
- The choice is saved with the meal (`Pilau with Rice, Posho · Side dish: Beans`) and shows on the cart, order, receipt, rider screen and Excel. The same meal with a different side dish is a separate cart line.
- Items are never hidden by name: an item called Beans can be both a side dish and an item sold on its own. To keep an item off the customers' menu, tick **Side only** on that item in Menu.

## Prepaid customers
- **Admin > Customers:** each customer has a **Prepaid ON/OFF** button. For prepaid customers you also get **Top up** (money received, with a note) and **History** (every top-up, order, refund and correction, with who did it and the balance after). A correction (deduct) needs a note and can never take the balance below zero.
- **Customer site:** a prepaid customer sees a **Prepaid account** payment option (selected automatically) showing their balance. Placing an order takes the total from the balance at once and the order is marked paid. If the balance is too low the order is refused with a clear message and the cart is kept; they can still choose cash or mobile money. Their balance shows on the home page and Profile (with recent history).
- **Cancel, reject or delete** a prepaid order and the money goes straight back to the account. **Restoring** a deleted prepaid order charges the account again (refused if the balance is too low, so top up first).
- **At the till:** the **Prepaid account** button lets cashiers charge a prepaid customer by name or phone.
- Prepaid orders can't be switched to another payment method; cancel them to refund instead.
- **Reports and Excel:** Prepaid account appears as a payment method, and "Prepaid top-ups" shows money received in advance (it is not counted as sales until the customer orders).
- **Available balance on the customer dashboard:** prepaid customers see "Available balance" in the header of every screen (tap it to open their account), as a banner at the top of My orders, on the home page and in Profile. It updates right after each order, cancellation or top-up. Other customers and guests never see it.

## Customer types, student plans, Glovo
- **Normal customers** order online or dine in as before. **Prepaid customers** pay from their account balance (see Prepaid customers). **Student plan** customers buy a plan and are served meals against it.
- **Student plans** (Admin or cashier > Student plans):
  - Admin taps **Sell a plan**: pick the student, Weekly / Monthly / Semester, Lunch / Supper / Both, and how they paid. The price fills in from Settings (weekly 40,000 or 80,000; monthly 160,000 or 320,000; semester 650,000 or 1,280,000) and the period from the day counts (7, 30 and 120 days). Both can be changed per sale.
  - **New student** creates an account for someone without the app and shows a generated password to hand over.
  - Each covered meal can be served once a day. Cashiers press **Serve lunch / Serve supper** and pick the food; students can also order their meal from the app (a card on the home page). Every meal includes a glass of water and weekend meals include a soft drink (soda or juice).
  - The menu is set in Settings > Student plans: Monday to Friday foods plus Peas / Beans / G.nuts; Saturday and Sunday stews and soft drinks.
  - Admin can serve for an earlier date (for catching up records). Cancelling or rejecting a plan meal frees it again.
  - Plan sales count as income on the day they are sold; the meals served are free orders so they never inflate sales. Reports show plans sold, meals served, and net profit includes plan sales.
- **Glovo** (Glovo nav): **Record Glovo order** opens the item picker; choose the foods, add the Glovo order number and date, save. It stays **Awaiting payment** and is not counted as sales. When Glovo pays, admin taps **Mark as paid** (enter the amount actually received and the date) or ticks several orders and marks them paid together. Reconciled orders then count as sales on the payment date; any difference (Glovo commission) is shown in Reports and Excel. **Undo** puts an order back to awaiting payment. Glovo orders have no packing fee and cannot be paid at the till.
- **Customers page:** filter by All / Normal / Prepaid / Student plan, search, **New customer**, **Clear balance** (one customer) and **Clear all prepaid balances** (needs the cancellation PIN). Every clear is recorded in the customer's history.

## Applying for a student plan, and clearing test data
- **Every customer (and guest) sees a Student plans card** on the home page: all prices, the weekday and weekend menu, and the glass of water and weekend soft drink. Tapping **See plans and apply** opens the plan sheet. Signed-in customers pick Weekly / Monthly / Semester, Lunch / Supper / Both, a start date and an optional note (school and student number), then **Apply**. Guests are asked to sign in first and come straight back to the plans.
- Admin sees **Applications waiting** at the top of Student plans (and a red count on the nav, with a pop-up when a new one arrives). **Approve** opens the usual sell sheet already filled in: change the plan or price if needed, record how they paid, and the plan starts. **Decline** takes an optional reason that the customer sees. Customers can have one waiting application at a time and can renew while on a plan.
- **Settings > Clear Glovo and prepaid test data:** shows live counts, then removes only what you tick. **Glovo orders** deletes every Glovo order (so Glovo received and awaiting figures disappear from Reports). **Prepaid money** deletes orders paid from prepaid accounts, the whole top-up and balance history, and sets all balances to zero; optionally it also switches Prepaid OFF for everyone. Student plans, normal sales, expenses and the menu are never touched. You must type DELETE to confirm.

## Side dish prices and packing, Glovo packing
- **Side dishes now have prices.** In Settings > Side dishes write each one with its price, e.g. `Beans=3000, Greens=2000, G-nut sauce=2500` (no price means free). Customers see the price next to each side dish in the dropdown, and the Add to cart button, cart, order and receipt all include it. Admin can also add a side dish with its price straight from the dropdown on any local food.
- **Packing for side dishes:** every side dish on a takeaway or delivery order adds a packing fee (UGX 500 by default, for each side dish and each portion; change it in Settings > Packing fee for each side dish). Dine-in orders have no packing.
- **Glovo orders now include packing**, because Glovo's price doesn't. The Glovo cart shows an editable Packing line, filled in automatically from the food packing fee plus the side dish packing; staff can change or zero it. It is part of the order total and is shown on the Glovo list.

## Prepaid money card
- Prepaid customers (and anyone with credit left) get a card on the **home page** and a full version on **Profile**: restaurant name, a Prepaid / Credit tag, the available balance, the account holder and an account number (PP- followed by their customer number). Tapping the home card opens Profile.
- The card turns **red with a Low balance tag** (and Profile shows a warning) when the balance falls below the limit set in **Settings > Warn prepaid customers when their balance falls below** (UGX 5,000 by default, 0 turns it off).
- Profile also shows **Spent this month / Topped up this month**, a **How to top up** panel with your MTN and Airtel merchant codes and phone number, and **Recent activity** (orders with their number, top-ups, refunds and corrections, each with the balance after).

## Side only (fix)
- Earlier versions hid any menu item whose name matched a side or side dish (for example Beans). That has been removed: **every item is visible to customers unless you tick Side only** on it in Menu. Staff and the till always see every item.

## Premium home page
- **Hero:** the restaurant name is set large in a stacked wordmark (Bricolage Grotesque), beside an enamel plate that cycles through your real item photos with steam rising. Tap the plate's tag to open that item. The hero's glow follows the time of day in Kampala (morning light, midday sun, evening ember, night) and its line changes with it. The intro plays once per visit and everything respects the phone's reduced-motion setting.
- **Add photos to make it shine:** the plate shows items that have a photo (offers first, up to six). Items without photos are skipped, so upload photos in Menu for your best dishes.
- **Categories** are a swipeable row of round plates. Below the item rows are **Order your way** (choose, pay, eat) and **Visit us** (tap-to-call for each phone number, WhatsApp, directions and social links, all taken from Settings).
- Colours: your brand orange in deep and bright shades (every card with white text passes contrast), with millet gold and enamel white accents.

## Bigger item cards
- Menu items are larger everywhere customers browse: taller photos, 16px names and prices, a bigger add button.
- On the home page each category shows its items as large cards in **two rows** that you swipe sideways (on wide screens they wrap into a normal grid). Category pages and search results are a two-column grid of large cards on phones.
- Fixed: the student plan card on the home page had white text on a pale background; it is now a dark orange card with clearly readable text.

## Premium admin dashboard
- **Dashboard** is the first page admins see after signing in (cashiers and waitresses still land on the till). It shows today's sales in large type with a plain-words comparison with yesterday and a bar for each hour of the day, orders paid and the average order, this month's net profit (sales plus student plans minus expenses, the same figure as Reports), how people paid today, a **Needs your attention** list (student plan applications, orders in the kitchen, unpaid open orders, Glovo awaiting payment, low stock, prepaid money held, student plans running), the latest orders and today's best sellers. Every row opens the page where you act on it, and there are quick buttons for a new order, a Glovo order, selling a plan and adding an expense. It refreshes every minute and whenever orders change.
- **Staff app look:** a darker sidebar with an ember glow, pages grouped under Overview, Service, Business, Team and setup and Account, a card showing who is signed in, Bricolage headings, softer cards, and a redesigned staff sign-in screen.

## Organised admin pages
- **Why things overlapped:** several admin pages (Menu items, customer rows, the customer profile, the sidebar footer) used layout classes that had no styling at all, so images, names and buttons stacked on top of each other. They are now styled, and a test fails if any class used by the staff app has no styling.
- **Customers:** each customer is one tidy row: avatar, full name and phone on their own, three figures (Orders, Total spent, Prepaid balance) and a few labelled buttons (Profile, Prepaid ON/OFF, Top up, Call, WhatsApp). Tap **Profile** (or the name) for the full profile: name, phone, customer since, orders, total spent, average order, prepaid balance, last order, student plan, recent orders and prepaid activity, plus every action (Top up, Clear balance, Wallet history, Message, Reset password, Call, WhatsApp).
- **Menu:** Items and Categories tabs. Each item is one compact row (picture, name, category and price, status tags) with an **Edit** button that opens its full form; opening another closes the first. Filter by category or search by name. **Add an item** is a collapsed box. Categories are rows with a packing fee box.
- **Settings:** split into labelled sections (Business, Payments, Delivery and packing, Sides and side dishes, Student plans, Orders and receipts, Security, Data tools), each with a one-line explanation, a jump bar at the top, and one **Save settings** bar pinned to the bottom.
- **Sidebar:** a scrolling page list with a pinned footer showing who is signed in and labelled Alerts / Install / Sign out buttons, so they never sit on top of the menu.
- **New order (till):** the payment buttons and Dine in / Take away options are now simple rows that wrap, so icons always sit above their labels.
