The project includes a small OAUTH service implemented in NodeJS. The implementation is purely for reference purposes and should not be used beyond development/PoC environment.

The source of service is in [this](https://github.com/aerisiot/secure-bootstrap-sms/tree/master/oauth-service.) folder. Run the following commands while in "oauth-service" folder. You will need node 7.x.x or higher on your server machine.

    //Download dependencies
    bash-3.2$ npm install
    npm WARN oauth-js@1.0.0 No repository field.
    added 173 packages in 2.429s
    //Start service
    bash-3.2
    bash-3.2$ node index.js
    [2018/02/21 05:52:57.217] [LOG]   Server running at: http://localhost:3000



Note that the service is running on HTTP port 3000. You can make few changes to force HTTPS or you can easily put this behind a load balancer.

To verify the service is running fine, hit the following URL in the browser and verify the response:

    URL: 
    http://localhost:3000
    
    Response:
    {
    app: "oauth",
    status: "OK",
    time: 1519221369512
    }

Since we will be accessing this endpoint from a Raspberry Pi which will be connected to a Cellular network, localhost will not work. Hence, I used the [ngrok](https://ngrok.com/) service for simple tunneling. ngrok allows me to run the service on my laptop and make it accessible from external devices or networks.

To use ngrok while your service is running and listening on port 3000, start another command/shell window and run the following:

    bash-3.2$ ./ngrok http 3000
    ngrok by @inconshreveable                                                            (Ctrl+C to quit)
    
    Session Status                online
    Account                       Narendra Sharma (Plan: Free)
    Update                        update available (version 2.2.8, Ctrl-U to update)
    Version                       2.1.18
    Region                        United States (us)
    Web Interface                 http://127.0.0.1:4040
    Forwarding                    http://54a5e4ce.ngrok.io -> localhost:3000
    Forwarding                    https://54a5e4ce.ngrok.io -> localhost:3000
    
    Connections                   ttl     opn     rt1     rt5     p50     p90
                                  0       0       0.00    0.00    0.00    0.00


You can now use the HTTPS forwarding url and try accessing the same "/about" path. You should get the same response.
    URL: 
    https://54a5e4ce.ngrok.io/about
    
    Response:
    
    {
    app: "oauth",
    status: "OK",
    time: 1519221904997
    }


One last thing before we are done with the oauth service setup is to configure the Public/Private keys. The key pair that was generated in the [Register device](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Register-device) step should be added to the oauth service secrets folder. It is best to rename the files to avoid making code changes. However, feel free to modify the "jwt.js" module in the source to read the private key from a different file or location.

We are now ready to perform an end-to-end test.

***
[>>>Test E2E solution](https://github.com/aerisiot/secure-bootstrap-sms/wiki/Test-E2E-solution)