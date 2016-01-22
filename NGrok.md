## Setting the config file

Set the http proxy to the IP address
Set the http to the port on localhost that the application will be running on

http_proxy: "http://xx.xx.xx.xx:80"
tunnels:
  client:
    proto:
      http: 50458

Configuring IISExpress

Right click on IISExpress in the windows toolbar, and select show all applications.

Select the application and click on the link for the config file, this will open the config file.

<bindings>
    <binding protocol="http" bindingInformation="*:50458:75075ff3.ngrok.com" />
    <binding protocol="http" bindingInformation="*:50458:localhost" />
</bindings>


Running ngrok

Run ngrok from the command line using…

ngrok.exe –config .ngrok 50458

Ensure that the command line tool is pointing to the correct directory
