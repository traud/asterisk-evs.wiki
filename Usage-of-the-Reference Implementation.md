The 3GPP EVS Reference Implementation (RI) is part of 3GPP TS [26.442](http://webapp.etsi.org/key/key.asp?GSMSpecPart1=26&GSMSpecPart2=442) (Fixed Point) and [26.443](http://webapp.etsi.org/key/key.asp?GSMSpecPart1=26&GSMSpecPart2=442) (Floating Point). You go for the latter, when your processor comes with a [FPU](http://en.wikipedia.org/wiki/Floating-point_unit).

The RI is an application which takes computer files and encodes/decodes those to/from various file formats. Furthermore, the RI is able to read whole RTP packets, again delivered as a computer file. This does not align with the architecture of Asterisk – I am not able to pipe data in the expected file format. Instead of using the RI as an application, I tried to leverage the RI as shared library. A similar approach was taken by the company PacketVideo when they [adopted](https://github.com/mstorsjo/platform_external_opencore) the RI of AMR-WB. That lead to the library [OpenCORE-AMR](http://sourceforge.net/p/opencore-amr/code/).  

I found no API reference to use the EVS RI as library. Therefore, I created this Wiki page to document its API. However, if you ever get aware of an official documentation, please, comment at the end of this Wiki. By the way, if you find an error in this Wiki page, please, comment as well – or even edit this page and correct the mistake directly.  

In the Reference Implementation, you use the following eight functions:
* `init_encoder`  
* `init_decoder`  
* `evs_enc`  
* `evs_dec`  
* `amr_wb_enc`  
* `amr_wb_dec`  
* `destroy_encoder`  
* `destroy_decoder`  

Two state machines are created for each call, one as encoder and one as decoder, because several frames inter-depend in EVS. In contrast to other audio codecs and their RI libraries, you do not use functions to configure the state machine but directly manipulate parameters of a C struct. The following tries to document all required parameters and their possible values.

## Decoder

* `Opt_AMR_WB`: 0 or 1 – flag indicating AMR-WB IO mode; must be set manually = not automatically set by `amr_wb_dec`
* `output_Fs`: 8000, 16000, 32000, 48000 – frame samples per minute; must be set before calling `init_decoder`
* `total_brate`: result of either `AMRWB_IOmode2rate[x]` or `PRIMARYmode2rate[x]`, where `x` is the last four bits of the ToC Byte, see 3GPP TS 26.445 A.2.2.1.2
* `ini_frame`: 0 to MAX_FRAME_COUNTER – must be increased after each decoded frame

The function `read_indices_from_djb` sets several further parameters. Therefore, I call it before `evs_dec`. The function `syn_output` helped me to convert from float to short; it does not change anything in the state machine of the decoder. When it comes to AMR-WB, the RTP payload is not in the order produced by the encoder but rearranged, see [RFC 4867 section 4.3.3](http://tools.ietf.org/html/rfc4867#section-4.3.3) and 3GPP TS 26.201 section 4.2.1. The company PacketVideo added this to their port of the AMR-WB RI. Therefore, such rearranging was not required with the library OpenCORE-AMR. With the EVS RI, several tables exits in `lib_com/mime.h` which are accessed indirectly via the main sorting table `sort_ptr`.

## Encoder

* `Opt_AMR_WB`: 0 or 1 – flag indicating AMR-WB IO mode; must be set manually = not automatically set by `amr_wb_enc`
* `Opt_DTX_ON`: 0 or 1
* `var_SID_rate_flag`: 1 – controls the interval of SID frames; 1 = automatic
* `Opt_RF_ON`: 0 or 1 – enables the channel-aware mode (only available with 13.2 kbit/s)
* `rf_fec_offset`: 0, 2, 3, 5, 7
* `rf_fec_indicator`: 0 or 1 – indicates LOW and HIGH
* `Opt_SC_VBR`: 0 or 1 – enables the variable bit-rate (VBR) mode at ~5.9 kbit/s; requires `Opt_DTX_ON = 1`, `total_brate = PRIMARYmode2rate[PRIMARY_7200]` and `max_bwidth` either `NB` or `WB`.
* `input_Fs`: 8000, 16000, 32000, 48000 – frame samples per minute; must be set before calling `init_encoder`
* `max_bwidth`: NB, WB, SWB, or FB
* `total_brate`: result of either `AMRWB_IOmode2rate[x]` or `PRIMARYmode2rate[x]`
* `codec_mode`: MODE1 or MODE2 – for details see `lib_enc/io_enc.c:io_ini_enc`
* `nb_bits_tot`: reports the total number of bits, which were created by `evs_enc`
* `ind_list`: Indice ind_list[MAX_NUM_INDICES] – an array which must be created once before calling `init_encoder`

The function `indices_to_serial` converts the table of indices (each index is filled with some amount of bits) to a serial stream of bits. The result is the RTP payload, which is send over the wire. The function `reset_indices_enc` resets all indices so they can be filled by the next call to `evs_enc`.