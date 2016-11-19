Currently, I am not aware of any other VoIP/SIP project offering 3GPP EVS. Consequently, you have to patch two Asterisk servers and run EVS between those. If you intend to add EVS to your VoIP/SIP project, please, have a look at the [usage of the 3GPP EVS Reference Implementation…](/traud/asterisk-evs/wiki/Usage-of-the-Reference%C2%A0Implementation)

The Asterisk transcoding module uses the maximum bit-rate (128 kbit/s) and full bandwidth (Fullband), which was negotiated through SDP. This is fine for a service like Asterisk, which is expected to be connected to a fast and error-free Internet. The mobile phone should dictate the maximum, not Asterisk. However, to learn more about EVS or saving data between two Asterisk installations, you want to reduce both bit-rate and bandwidth. Because the configuration file `/etc/asterisk/codecs.conf` is not leveraged yet for EVS, this is done through the struct `default_evs_attr` in the source file `res/res_format_attr_evs.c`:  

## Bit-rate (br)
`.br_send = 0x1ffe`  
`.br_recv = 0x1ffe`  
These are bitfields with 13 bits, representing the table A.6 in [3GPP TS 26.445](http://webapp.etsi.org/key/key.asp?GSMSpecPart1=26&GSMSpecPart2=445). The hexadecimal number `0x1ffe` says that bit 1 to bit 12 are enabled (value = 1). Bit 0 is disabled (value 0). Each bit indicates a bit-rate, for example bit 1 is SC-VBR (~5.9 kbit/s), bit 4 is 9.6 kbit/s, and bit 12 is 128 kbit/s. Because `0x1ffe` has all bit-rates enabled, this gives a maximum of 128 kbit/s. To limit the overall bit-rate, you disable each individual bit-rate. Or stated differently, you turn its bit to zero. I am using the calculator of my computer for that, because it can be turned into a ‘Programmer’ mode. Some examples:  
`.br_send = 0x001e` and  
`.br_recv = 0x001e` 
limit the bit-rate to 9.6 kbit/s.  
`.br_send = 0x003e` and  
`.br_recv = 0x003e` 
limit the bit-rate to 13.2 kbit/s.  
`.br_send = 0x0020` and  
`.br_recv = 0x0020` 
limit the bit-rate exactly to one bit-rate (bit 5 = 13.2 kbit/s) and disables not only all higher but also all lower bit-rates. This is not recommended because such an offer is going be rejected by the remote party, when that party does not allow that bit-rate as well – but this is allowed in the standard.

## Bandwidth (bw)
`bw_send = 0x1e` and  
`bw_recv = 0x1e` 
are a bitfield again, this time with 5 bits. Bit 4 indicates the bandwidth Fullband (FB). Bit 1 indicates Narrowband (NB). If you want to  limit your Asterisk for voice (and not music), you could go for  
`bw_send = 0x06` and  
`bw_recv = 0x06` 
which gives Wideband (WB) as maximum.  
`bw_send = 0x0e` and  
`bw_recv = 0x0e` 
which gives Super-Wideband (SWB) as maximum.  

## AMR-WB
Instead of using EVS, you can even go for AMR-WB. For this, you change to  
`evs_mode_switch = 1`  
which begins the session with AMR-WB. If you use another Asterisk as remote party, the session is going to stick to AMR-WB because there is no reason for Asterisk to change the session to EVS. This way, you can test AMR-WB. In case of AMR-WB, the bit-rate is controlled via  
`mode_set = 0x1ff`  
another bitfield, with a slightly different usage because not only the value `0x1ff` but also `0` enables all bit-rates. Bit 8 enables 23.85 kbit/s (mode 8) and bit 0 enables 6.60 kbit/s (mode 0). For example,  
`mode_set = 0x007`  
limits the maximum bit-rate to mode 2 (12.65 kbit/s) which is the default bit-rate of 3G (WCDMA aka UMTS) and 2G (CS aka GSM). The lower bit-rates are useful if you did not get a full-rate channel in GSM ([Half Rate](http://en.wikipedia.org/wiki/Half_Rate)).

## Conclusion
While playing with those different bit-rates, you might notice only a small difference in overall data usage. This is because the audio codec is embedded into other protocols (RTP, UDP, and IP). These three protocols (and the bearer protocol, like Ethernet or Wi-Fi) add a [significant](http://de.wikipedia.org/wiki/Internet_Low_Bitrate_Codec#Modi) amount of bytes. If you use sRTP, this overhead is even bigger. The benefit of EVS (and the Opus Codec) are their adaptiveness to congestion while being in a call. Without re-negotiation on the SDP layer, the audio codec is able to switch for a lower bit-rate. However until today, this cannot be not leveraged with Asterisk, because a transcoding module is not aware of the underlying (RTP) channel and its statistics (RTCP). Nevertheless in a scenario with an Asterisk server, it should be the remote party – a mobile phone – which adapts to its circumstances. Asterisk then follows this thanks to a Codec-Mode-Request (CMR), which the mobile phone sends to Asterisk and which are honored by this transcoding module.