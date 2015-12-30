Welcome to the dynamic_vlan wiki!

**Zdroje**

http://www.firewall.cx/networking-topics/vlan-networks/designing-vlans/217-dynamic-vlans.html

http://www.samuraj-cz.com/clanek/vlan-virtual-local-area-network/

http://www.hp.com/rnd/support/config_examples/gvrp_use.pdf

http://community.brocade.com/dtscp75322/attachments/dtscp75322/EthernetSwitchesRouters/140/1/Guide+on+Configuring+Dynamic+vlan+802.1x+Authentication_1.pdf

http://tw.sophos.com/sophos/docs/eng/manuals/nacadv8021x_32_tgeng.pdf

http://www.kis.fri.uniza.sk/~palo/Netacad/LST/ccna3/CCNA3_Ch3-Ch4-VLANs,vtp.pdf

http://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst4500/12-2/20ew/configuration/guide/config/vmps.pdf

http://wh.cs.vsb.cz/sps/images/a/a3/DSLAM-VLAN_lic060_wal073_hor460.pdf

http://www.juniper.net/techpubs/en_US/junos13.2/information-products/pathway-pages/subscriber-access/dynamic-vlans/subscriber-management-dynamic-vlans.pdf 

http://www.slideshare.net/sanss40/vlan-10706040

https://sites.google.com/site/amitsciscozone/home/switching/dynamic-vlan-membership

http://www.cisco.com/c/en/us/support/docs/wireless-mobility/wireless-vlan/71683-dynamicvlan-config.html 

Nastavení proxy

export http_proxy=http://192.168.1.1:800
export https_proxy=http://192.168.1.1:800

Cisco tutorials ---> http://cisco.edu.mn/Download/CCNA_R&S_1_Lab_Activities/

https://dani33l.wordpress.com/?s=radius+server - konfigurace radius serveru

http://computerworld.cz/internet-a-komunikace/zabezpecte-si-wi-fi-v-rezimu-enterprise-51826 - výhody

https://www.howtoforge.com/how-to-set-up-a-wireless-network-using-wpa-wpa2-with-radius-authentication-with-ciitix-wifi-p2 - konfigurace daloradius

PEAP
PEAP je metoda ověřování, která pomocí protokolu TLS zvyšuje zabezpečení dalších protokolů ověřování EAP. Ověřování PEAP poskytuje následující výhody: Šifrovací kanál sloužící k ochraně metod EAP s protokolem PEAP, obsah dynamického klíče generovaný z protokolu TLS, rychlé obnovení připojení (schopnost opětovného připojení k bezdrátovému přístupovému bodu pomocí klíčů relace uložených v mezipaměti, které umožňují rychlý přechod mezi bezdrátovými přístupovými body) a ověření serveru, které lze použít k ochraně proti zavedení neoprávněného bezdrátového přístupového bodu.
Proces ověření PEAP
Proces ověření PEAP se skládá ze dvou fází:
Ověření serveru a vytvoření šifrovacího kanálu protokolu TLS. Server provede vlastní identifikaci u klienta odesláním informací certifikátu klientovi. Jakmile klient ověří identitu serveru, bude generován hlavní tajný klíč. Pomocí klíčů relace, které jsou odvozeny od hlavního tajného klíče, bude potom vytvořen šifrovací kanál protokolu TLS, který bude šifrovat veškerou následnou komunikaci mezi serverem a bezdrátovým klientem. 
Spojení pomocí protokolu EAP a ověření uživatele a klientského počítače. Celé spojení pomocí protokolu EAP mezi klientem a serverem je zhuštěno do šifrovacího kanálu protokolu TLS. Při použití protokolu PEAP můžete k ověření uživatele a klientského počítače použít libovolnou z několika metod ověřování EAP, například hesla, karty Smart Card a certifikáty.
Klíče relace generované během procesu ověření PEAP poskytují obsah klíče šifrovacím klíčům WEP (Wired Equivalent Privacy), které šifrují data odesílaná mezi bezdrátovými klienty a bezdrátovými přístupovými body.

https://networklessons.com/wireless/peap-and-eap-tls-on-server-2008-and-cisco-wlc/ - návod

https://www.youtube.com/watch?v=g-0MM_tK-Tk - youtube návod

http://www.gljs.sk/linux/radius.html - slovenský návod (ZeroShell)

https://www.vutbr.cz/www_base/zav_prace_soubor_verejne.php?file_id=14670 - 802.x
