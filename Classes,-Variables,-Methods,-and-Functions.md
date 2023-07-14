Classes:
:Vendor:
    Base class for the Vendor objects. Holds basic information about a vendor.
    Variables:
        :vendor_id: Vendor ID number. A string typically consisting of 5 integers
            followed by two letters. May also have a suffix of two additional integers.
        
        :data: a pandas dataframe consisting of the raw data pulled from a SQL query.
            The dataframe will include a vendor ID, vendor name, vendor contact names, 
            vendor contact email addresses, CS, primary  product director name 
            and email address. 

        :vendor_contacts: a dictionary keyed by ther person's name, with their email address as the value.

        :name: The vendor name

    Methods:
        :__init__: Initializes the variables, nothing special.

        :get_data: Queries the data specific to this vendor from the main dataframe pulled from get_all_data.

        :get_vendor_contacts: Queries the contacts specific to this vendor from the main dataframe pulled from
            get_all_data and compiles a dictionary keyed by the person's name with their email address as the value.

:French_Vendor:
    A child class of the Vendor class. Inherits all attributes and methods from the parent class.

    Variables:
        :french_status: The current french compliance status of this vendor in the Supplier Management System.

        :cs: The Strategic Business Unit that this vendor belongs to

        :cs_team: A dictionary of  contacts keyed by their name with their email addresses as their values.

    Methods:
        :__init__: Initializes the variables specific to this class as well as calls the constructor from the 
        parent class.

        :get_frenchstatus: Pulls the french compliance status from the dataframe pulled from the get_all_data
            function.

        :get_cs_team: Pulls the applicable  contacts from the  CS for this vendor from the dataframe 
            pulled from the get__data function and compiles a dictionary keyed by the person's name with their
            email address as the value.

        :create_email: Checks if the previous email was sent to the same recipients. If the recipients were 
            duplicated, the program moves to the next vendor.Creates a "To" and "Cc" list with correct formatting, 
            opens an outlook email object, inserts the To and Cc list, a subject, an HTML body, and attaches the 
             Supplier Guidelines PDF before sending the email.

Global Variables:
    last_to_list: A list of the last recipients an email was sent to. 

Functions:
    :get_all_data: Queries the applicable snowflake tables to retrieve vendor codes, vendor names, contacts,
        contact email addresses, the CS, and the product director name and email address. Places this info into a 
        pandas dataframe. Uses string formatting to prevent SQL injection.

    :get__data: Queries the applicable  snowflake tables to retrieve CS contacts and email addresses.

    :sf_connection: Opens the connection with snowflake, authenticates, executes the query, and then closes 
        the connection.