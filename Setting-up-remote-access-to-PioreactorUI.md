If you would like to expose the PioreactorUI to view over the internet (no authentication is provided however), you can use a service like [Ngrok](https://ngrok.com/) to do so. The following are the steps to take:

1. Sign up for ngrok - the free plan is all we need. 
0. You'll needed to decide on a name that will be part of your custom url. After deciding, to `config.ini`, add 
    ```
    [remote]
    ws_url=<some_name>ws.ngrok.io
    ngrok_authtoken=<you_ngrok_auth_token>
    ```
1. Download app to the Pi: `wget -o ngrok.zip https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-arm.zip`
2. Unzip `unzip ngrok-stable-linux-arm.zip`
3. Make `/opt/ngrok/` folder: `sudo mkdir /opt/ngrok`
4. Move `ngrok` file there: `sudo mv ngrok mkdir /opt/ngrok`
5. Add authtoken: `/opt/ngrok/ngrok authtoken $(crudini --get ~/.pioreactor/config.ini remote ngrok_authtoken)`
6. Edit the following: `nano ~/.ngrok2/ngrok.yml`
```
authtoken: <should be your auth token>
tunnels:
  ui:
    proto: http
    addr: 9000
    subdomain: <some_name>
    inspect: false
  ws:
    proto: http
    addr: 9001
    subdomain: <some_name>ws
    inspect: false
```
5. Run in background `nohup /opt/ngrok/ngrok start ui ws --config ~/.ngrok2/ngrok.yml &`
7. Should be able to go to: `<some_name>.ngrok.io` and see your UI over the internet. 