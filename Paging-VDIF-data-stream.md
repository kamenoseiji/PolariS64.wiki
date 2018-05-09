The minimum time resolution for the spectral data is 0.1 sec (10-Hz dump rate), which accommodates the FMLO demodulation pattern. Received VDIF data stream within 0.1 sec will be stored in a page. PolariH prepares 2 x N_thread pages as a buffer between 10GbE network and FFT module. Here N_thread is the number of threads. Each thread attributes an ADC.

|   | part 0 | part 1 |
|--:|-------:|-------:|
| thread 0 | Page 0 | Page 1 |
| thread 1 | Page 2 | Page 3 |
| thread 2 | Page 4 | Page 5 |
| thread 3 | Page 6 | Page 7 |

While VDIF_store is writing part 1, cuda_fft_xspec reads part 0 for segment-formatting, FFT, and accumulation within 0.1 sec. Each page has PageSize = fsample x qbit / PAGEPERSEC x 8) bytes, where fsample is the sampling frequency [sps], qbit is the quantization bits [bit/sample], and PAGEPERSEC = 10 [Hz]. 8 comes from [byte/bit].

* Pointer to each page: The address offset to the p-th page is given by PageSize x (thread_id x 2 + part_id), where part_id = Page_id & 0x01.
* Write pointer to each frame inside a page: Each VDIF frame (1312 bytes) consists of 32-byte header and 1280-byte data. Frame ID and thread ID is described in the VDIF header. The write pointer of the frame data is offset from the page address by (frameID % FramePerPage) x VDIFDATA_SIZE, where VDIFDATA_SIZE = 1280 [bytes] and FramePerPage = PageSize / VDIFDATA_SIZE.