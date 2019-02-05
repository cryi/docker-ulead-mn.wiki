To setup ULEAD MN ASAP:

0. get your masternode privkey based on masternode setup guide and proceed with steps below
1. - `git clone "https://github.com/cryi/AMS.git" ulead-mn && cd ulead-mn && chmod +x ./ams`
<br>or
   - `wget https://github.com/cryi/AMS/archive/master.zip && unzip -o master.zip && mv ./AMS-master ulead-mn && cd ulead-mn && chmod +x ./ams`

\# as root or with sudo

2. `./ams --full --user=ulead--node=ULEAD_MN --auto-update-level=2 -se=ip=[external ip] -se=masternodeprivkey=[MN privkey]`
3. Check last lines for node status - `Up About a minute (healthy)` means node is running properly
4. Activate alias in wallet
5. `./ams -i` check after few minutes for MN_STATUS
   `MN_STATUS: "Masternode successfully started"` means masternode is working properly