**Program Functionality:** 
> Will pull all vendors from Snowflake that have a french compliance status that is considered non-compliant along with all applicable contacts listed for the vendor and their information. Also pulls all applicable CS contacts. Compiles this information for each vendor as its own object, each having attributes such as: vendor code, vendor name, french compliance status, vendor contacts, and contacts.

> The program then iterates over each vendor object and generates an email that will be sent to the vendor contacts, CCd to the CS team. The email will outline the notification to the vendor what action must be taken, as well as attach a PDF copy of the Packaging Standards, before sending the email.

> For optimization purposes, the program will also track the overall process time the program takes to complete.