# SimpleXMLRPC for PHP4
**_(but also works with PHP5)_**

SimpleXMLRPC differs from other XMLRPC PHP implementations because of
the automatic conversion of a PHP array to an XMLRPC message and VISA VERSA.
So no difficult things with XMLRPC types.

It's all being done automatically!

Every class can be 'converted' into an XMLRPC class. 
Just add some extra members and functions to the class and the class is recognised by the XMLRPC server.

Validator1 (from the testServer script) is the interface class (PHP4 did not have interface classes at the time) that shows the members and functions that you have to add to a class.

So an inheritance/extend from this class should do the trick.

    class SimpleXMLRPCInterface {

        public $simpleXMLRPCMethodName;
        public $simpleXMLRPCMethodArguments;
        public $simpleXMLRPCMethodDocumentation;



        ////
        //! Constructor
        // PRE  : 
        // POST : Class members are initialized
        function SimpleXMLRPCInterface () {
            # Setting the name of the method
            $this->simpleXMLRPCMethodName          = ' ';
            $this->simpleXMLRPCMethodArguments     = ' ';
            $this->simpleXMLRPCMethodDocumentation = ' ';
        }





        ////
        //! SimpleXMLRPCServerReceive is a function used to receive data from an XMLRPC request
        // PRE  : 
        // POST : 
        function SimpleXMLRPCServerReceive ($receivedDataArray) {
        }





        ////
        //! SimpleXMLRPCServerResponse is a function that returns a XMLRPC repsonse
        // PRE  : 
        // POST : XMLRPC response
        function SimpleXMLRPCServerResponse () {
        }
    }

Besides CURL there are NO special DEPENDENCIES.
A normal installation of PHP4 should do it!

Short example of a SimpleXMLRPC communication:


    <?php
    require_once ('simpleXMLRPCClient.class.php');

    $server_path     = '/simplexmlrpc/index.php';
    $server_hostname = 'localhost';
    $sendHTTPS       = 0;
    $serverPort      = NULL;


    $xmlrpc = new SimpleXMLRPCClient ();
    $xmlrpc->debug = 0;
    $xmlrpc->SetXMLRPCServer ($server_hostname, $server_path, $serverPort, $sendHTTPS);

    # Array that we want to send
    $arrayOfStructs = Array ( Array ('curly' => 3),
                              Array ('curly' => 2)
                            );

    # Create the XMLRPC message with the methodName
    $xmlrpc->CreateXMLRPCMessage ('validator1.arrayOfStructsTest');

    # Now we simply add the array we want to send with the message
    $xmlrpc->AddArray ($arrayOfStructs);

    # And now we send it and we get back an array
    $array = $xmlrpc->SendXMLRPC ();

    # print out the returned array
    print_r ($array);

    ?>

SimpleXMLRPC checks what kind of array is added with the AddArray function.
Because an array is actually a map in PHP all arrays are associative.
To make a distinction between a normally called 'normal' array and an
associative array SimpleXMLRPC checks if all the keys are of type integer
and are increasing in value with 1.
If not then it's assumed that it's an associative array.

THE 'NORMAL' ARRAY HAS TO BE FRESH (NOT MODIFIED) OTHERWISE
THE INDICES MIGHT NOT BE INCREASING WITH 1.

PS: To test the server you can use the build-in HTTP server that comes with PHP5

    php -S localhost:8000