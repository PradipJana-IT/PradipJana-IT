# Internet Troubleshooting Process

Internet not working? Don't guess. Test layer by layer.

## The Process

1. **Cable** - Is the cable plugged in properly?
2. **Link Light** - Is the light blinking on the LAN port?
3. **IP Address** - Run `ipconfig`. Did the PC get a valid IP?
4. **Gateway** - Ping the gateway. Can the PC reach the door of the network?
5. **8.8.8.8** - Ping 8.8.8.8. Can the PC reach the internet by number?
6. **Ping by Name** - Ping google.com. Can the PC reach the internet by name?
7. **nslookup** - Run `nslookup google.com`. Is DNS answering?
8. **Browser** - Open a website. Does it actually work?

## How to Read the Result

- 8.8.8.8 works, google.com does not: Internet is fine, DNS is broken.
- Gateway works, 8.8.8.8 does not: Problem is beyond the office network.
- Gateway does not work: Problem is inside, between the PC and the gateway.
- No valid IP: Check cable, switch port, and DHCP.

## My Biggest Lesson

A reply proves something works.
But no reply does not always prove it is broken.

Still learning, one problem at a time.
