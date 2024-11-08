## Users
ID: US-101
Title: Browse products
Story: As any user, I want to browse product categories so that I can explore different items available.
Steps:
-Open the homepage.
-Click on the "Categories" menu.
-Select a category (e.g., Coffee Products).
-Verify that products in that category are displayed.
Expected Outcome: Products under the selected category are displayed accurately.

ID: US-102
Title: Support Multilingual Users
Story: As a user, I want to switch between multiple languages on the platform so that I can use the website in my preferred language.
Steps:
-Open the homepage.
-Select the language switcher.
-Choose a different language.
-Verify that the interface language updates accordingly.
Expected Outcome: The site’s content and UI elements display in the selected language.

ID: US-103
Title: Search/Filter products
Story: As any user, I want to search/filter products.
Steps:
-Type a keyword into the search bar (e.g., "laptop").
-Apply a filter (e.g., price range).
-Click the search icon.
-Verify that relevant products are shown.
Expected Outcome: Products matching the search and filters are displayed.

ID: US-104
Title: Login
Story: As any user, I want to login.
Steps:
-Navigate to the login page.
-Enter a valid username and password.
-Click the "Login" button.
-Verify that the user is redirected to the homepage.
Expected Outcome: User successfully logs in and is taken to the homepage.


ID: US-105
Title: Register
Story: As any user, I want to register a buyer or seller account.
Steps:
-Open the registration page.
-Select "Buyer" or "Seller" account type.
-Enter required information and submit.
-Verify the account creation success message.
Expected Outcome: User successfully registers and can log in.

ID: US-106
Title: Compare
Story: As any user, I want to compare two products.
Steps:
-Select two products to compare.
-Click the "Compare" button.
-Verify that comparison details are shown side-by-side.
Expected Outcome: A comparison page displays key information for both products.

ID: US-107
Title: Create Support Ticket
Story: As any user, I want to create a support ticket.
Steps:
-Navigate to the support page.
-Fill in ticket details and submit.
-Verify confirmation message for ticket submission.
-Expected Outcome: User receives a confirmation that their support ticket was submitted.

## Buyer
ID: US-201
Title: Buyer Account Creation 
Story: As a buyer, I want to create an account that can buy products.
Steps: Same as US-105.

ID: US-202
Title: View Product Information
Story: As a buyer, I want to view detailed information about a product when I select it so that I can make informed purchase decisions.
Steps:
-Browse products.
-Click on a product to view its details.
-Verify that detailed information is shown.
Expected Outcome: The product details page displays complete and accurate information.

ID: US-203
Title: Block Seller
Story: As a buyer, I want to block a seller.
Steps:
-Go to a seller’s profile.
-Select the "Block" option.
-Confirm the action.
Expected Outcome: The seller is blocked, and future interactions with this seller are restricted.

ID: US-204
Title: Report Seller
Story: As a buyer, I want to report a seller.
Steps:
-Go to a seller’s profile.
-Click on "Report" and provide a reason.
-Submit the report.
Expected Outcome: A confirmation appears that the report was submitted.

ID: US-205
Title: Add to cart
Story: As a buyer, I want to add items to my shopping cart so that I can purchase multiple products at once.
Steps:
-Select a product.
-Click "Add to Cart."
-Verify that the item appears in the shopping cart.
Expected Outcome: Product is added to the cart.

ID: US-206
Title: Proceed to Checkout
Story: As a buyer, I want to proceed to checkout from my cart so that I can complete my purchase.
Steps:
-Open the shopping cart.
-Click "Checkout."
-Enter payment and delivery information.
-Submit order.
Expected Outcome: The order is placed successfully.


ID: US-207
Title: Track order
Story: As a buyer, I want to track my order status so that I know when my purchase will be delivered.
Steps:
-Log in as a buyer.
-Go to the "Order History" or "Track Order" section.
-Select an order to view its status.
Expected Outcome: The order status (e.g., processing, shipped, delivered) is displayed.

ID: US-208
Title: Write product review
Story: As a buyer, I want to write a review for a purchased product so that I can share my experience with others.
Steps:
-After an order is delivered, navigate to the product’s page.
-Click on "Write a Review."
-Enter review details and submit.
Expected Outcome: The review is added to the product page.


ID: US-209
Title: Remove from Cart
Story: As a buyer, I want to remove items from my shopping cart so that I can modify my selection before purchase.
Steps:
-Open the shopping cart.
-Click "Remove" next to an item.
-Verify that the item is removed from the cart.
Expected Outcome: Item is successfully removed from the cart.

ID: US-210
Title: Update Cart Quantity
Story: As a buyer, I want to change the quantity of items in my cart so that I can adjust the number of products I want to buy.
Steps:
-Go to the shopping cart.
-Change the quantity for an item.
-Verify that the updated quantity and total cost are reflected.
Expected Outcome: Quantity is updated in the cart.

ID: US-211
Title: Return Product
Story: As a buyer, I want to return a product.
Steps:
-Access order history and select a delivered order.
-Click "Return Product" and provide a reason.
-Submit the return request.
Expected Outcome: Return request is processed, and the buyer receives confirmation.

## Seller
ID: US-301
Title: Seller Account Creation
Story: As a registered business (seller), I want to be able to be confirmed as a business by the software engineers/website and be able to sell products I have.
Steps: Same as US-105.

ID: US-302
Title: List products for sale
Story: As a registered business, I want to add new products for sale so that customers can purchase them from the store.
Steps:
-Log in as a seller.
-Navigate to the "Add Product" page.
-Enter product details and submit.
-Verify that the product appears in the seller’s catalog.
Expected Outcome: Product is listed in the catalog and visible to buyers.

ID: US-303
Title: Manage inventory
Story: As a registered business, I want to update my inventory levels so that customers can see the availability of my products.
Steps:
-Go to the "Inventory" section.
-Adjust product quantities.
-Save changes.
Expected Outcome: Inventory updates are saved and reflect in the product availability.

ID: US-304
Title: View sales reports
Story: As a registered business, I want to access sales data so that I can analyze my performance over time.
Steps:
-Log in as a seller.
-Access the "Sales Reports" section.
-Select the desired date range.
-Verify that accurate sales data is shown.
Expected Outcome: Sales reports display correct sales metrics.

ID: US-305
Title: Handle returns
Story: As a registered business I want to process return requests so that I can handle product returns efficiently.
Steps:
-Log in as a seller.
-Go to the "Returns" section.
-Review pending return requests and approve or deny each one.
Expected Outcome: Return status updates accordingly, and the buyer is notified.

ID: US-306
Title: Update Product Information
Story: As a registered business, I want to update product listings so that customers can view accurate and current information.
Steps:
-Go to "My Products" or "Product Listings."
-Select a product and edit its information (e.g., price, description).
-Save changes.
Expected Outcome: Updated information appears on the product page.

ID: US-307
Title: Block Buyer
Story: As a registered business, I want to block a buyer.
Steps:
-View buyer profiles or interactions.
-Select the option to block a problematic buyer.
-Expected Outcome: Blocked buyer is restricted from interacting with the seller’s products.

ID: US-308
Title: Report Buyer
Story: As a registered business, I want to report a buyer.
Steps:
-View buyer profiles or interactions.
-Select "Report" and provide a reason.
Expected Outcome: Report is submitted to admins for review.


## Admin
ID: US-401
Title: Admin Account Creation
Story: As an admin, I would like to receive an account by the software engineers made purposefully for admins to handle the website.
Steps:
-Admin receives login credentials.
-Log in with the provided credentials.
-Verify that admin-specific options are available.
Expected Outcome: Admin has access to admin controls.


ID: US-402
Title: Manage product listings
Story: As an admin, I want to approve or delete product listings.
Steps:
-Log in as admin.
-Go to "Product Listings" management.
-Approve or delete a product.
-Verify that changes are saved and reflect on the user side.
Expected Outcome: Product listings are updated as per admin’s actions.


ID: US-403
Title: Monitor site activity
Story: As an admin, I want to view site analytics so that I can track sales performance and user activity.
Steps:
-Log in as admin.
-Access the "Analytics" or "Site Activity" section.
-Select the desired metrics (e.g., user activity, sales).
Expected Outcome: Analytics data displays relevant metrics.

ID: US-404
Title: Handle customer complaints
Story: As an admin, I want to manage customer support requests so that I can resolve issues efficiently.
Steps:
-Log in as admin.
-Access the "Support Requests" or "Complaints" section.
-Review complaints and respond to each.
Expected Outcome: Each complaint is marked as resolved or escalated.

ID: US-405
Title: Block/Approve new accounts
Story: As an admin, I want to block/approve new accounts.
Steps:
-Go to the "User Management" section.
-Review pending accounts and select to approve or block.
Expected Outcome: Approved accounts are activated; blocked accounts are restricted.

ID: US-406
Title: Remove/Approve products
Story: As an admin, I want to remove/approve products.
Steps:
-Access "Product Management" as an admin.
-Review products and approve or remove them from the site.
Expected Outcome: Approved products are available to users; removed products are taken down.

ID: US-407
Title: Suspend Accounts
Story: As an admin, I want to Suspend accounts.
Steps:
-Go to "User Management."
-Select an account and choose "Suspend."
Expected Outcome: Suspended users lose access to the site’s features.
