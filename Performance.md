Cross Time DSP is encode limited.  The extent of this varies with the audio formats in use but, in the typical case of processing 16 bit FLAC for 24 bit FLAC output, single core decode and DSP rates typically exceed 30 and 20 MS/s on Intel 4th generation hardware ([Haswell](https://en.wikipedia.org/wiki/Haswell_(microarchitecture))) whereas quad core encoding runs in the 8-9 MS/s range.  Decode and encode are performed by Windows Media Foundation, limiting optimization of Cross Time DSP proper to improvements of a few percent in total processing time per album by reducing cores' DSP workload to increase their availability for encoding.

Internally, Cross Time DSP consists of a C# application layer, a C++/CLI DSP interface, and C++ filter implementations.  In best cases Visual Studio 2015 Update 3's C# compiler generates DSP code of speed equivalent to comparable code in C++.  C# is typically about 5% slower than C++ with SIMD intrinsics offering another 5%.

### v0.5.1.0
This is a performance tuning release.  Findings include

* C++/CLI compilation with maximum optimization (/Ox), intrinsics enabled (/Oi), or favoring fast code (/Ot) results in code a few percent slower than simply setting maximize speed (/O2).
* C++ and C++/CLI compilation for AVX and AVX2 (/arch) results in code a few percent slower than compilation limited to older instruction sets.  Similarly, basic application of AVX, AVX2, and FMA intrinsics to biquads and first order filters processing doubles is 5-10% slower than SSE2 intrinsics.  This may be due to more parallel Haswell ALU lane assignments with SSE2, though some contribution from increased _m256d cache line misses relative to _m128d is likely.
* Biquad and first order filter loop unrolling of 2 and 4x is 1-2% slower than not unrolling.
* Scalar code is faster than SSE2 intrinsics when processing blocks of less than 32 doubles.
* Code of the form *(pointer + offset) is no slower than *(pointer); pointer += stride.  It may be 1-2% faster.
* Use of _mm_load_pd() and _mm_store_pd() when managed memory alignment permits offers no advantage over _mm_loadu_pd()  and _mm_storeu_pd().
* C# compilation responds well to index offsets known at compile time, producing DSP code about 50% faster.  C++/CLI and C++ compilation exhibits similar behavior.  This is consistent with experience elsewhere.
* C# compilation for x64 results in code about 10% faster DSP than compilation for AnyCPU.