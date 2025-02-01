**2025-01-31**

- Checked tyler's llama example test. I can replicate the error:

```
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/rodolfo/.local/src/tinygrad/tinygrad/renderer/__init__.py", line 132, in render
    def render(self, name:str, uops:list[UOp]) -> str: raise NotImplementedError("needs a renderer")
                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
NotImplementedError: needs a renderer
```

- Did not look much into it, but I did notice using DEBUG=2 that there was no reference to WEBGPU device being used:

```
*** DISK:ll    1 view  1000000 @ 0                         arg  2 mem  0.00 GB
opened device CLANG from pid:68367
*** CLANG      2 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    143.97us/     0.14ms (     0.00 GFLOPS    6.9|6.9     GB/s) ['data']
*** DISK:ll    3 view  1000000 @ 1000000                   arg  2 mem  0.00 GB
*** CLANG      4 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    141.23us/     0.29ms (     0.00 GFLOPS    7.1|7.1     GB/s) ['data']
*** DISK:ll    5 view  1000000 @ 2000000                   arg  2 mem  0.00 GB
*** CLANG      6 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    144.53us/     0.43ms (     0.00 GFLOPS    6.9|6.9     GB/s) ['data']
*** DISK:ll    7 view  1000000 @ 3000000                   arg  2 mem  0.00 GB
*** CLANG      8 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    158.14us/     0.59ms (     0.00 GFLOPS    6.3|6.3     GB/s) ['data']
*** DISK:ll    9 view  1000000 @ 4000000                   arg  2 mem  0.00 GB
*** CLANG     10 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    150.16us/     0.74ms (     0.00 GFLOPS    6.7|6.7     GB/s) ['data']
*** DISK:ll   11 view  1000000 @ 5000000                   arg  2 mem  0.00 GB
*** CLANG     12 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    145.81us/     0.88ms (     0.00 GFLOPS    6.9|6.9     GB/s) ['data']
*** DISK:ll   13 view  1000000 @ 6000000                   arg  2 mem  0.00 GB
*** CLANG     14 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    126.30us/     1.01ms (     0.00 GFLOPS    7.9|7.9     GB/s) ['data']
*** DISK:ll   15 view  1000000 @ 7000000                   arg  2 mem  0.00 GB
*** CLANG     16 copy    1.00M,   CLANG <- DISK:ll         arg  2 mem  0.00 GB tm    134.51us/     1.14ms (     0.00 GFLOPS    7.4|7.4     GB/s) ['data']
```

- But using my minimal code:

```
*** WEBGPU     1 copy 1321.08M,  WEBGPU <- DISK:/h         arg  2 mem  1.32 GB tm    577.40ms/   577.40ms (     0.00 GFLOPS    2.3|2.3     GB/s) ['to']
*** WEBGPU     2 E_15625_16_4                              arg  2 mem  1.32 GB tm     35.26us/   577.43ms (   283.58 GFLOPS   56.7|340.3   GB/s) ['data']
opened device CLANG from pid:68800
*** CLANG      3 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3902.90us/   581.34ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU     4 E_15625_16_4n1                            arg  2 mem  1.32 GB tm     32.26us/   581.37ms (   372.02 GFLOPS   93.0|372.0   GB/s) ['data']
*** CLANG      5 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3179.85us/   584.55ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU     6 E_15625_16_4n2                            arg  2 mem  1.32 GB tm     31.94us/   584.58ms (   375.75 GFLOPS  125.3|375.8   GB/s) ['data']
*** CLANG      7 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3193.22us/   587.77ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU     8 E_15625_16_4n3                            arg  2 mem  1.32 GB tm     32.32us/   587.81ms (   371.29 GFLOPS  154.7|371.3   GB/s) ['data']
*** CLANG      9 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3240.33us/   591.05ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU    10 E_15625_16_4n4                            arg  2 mem  1.32 GB tm     32.19us/   591.08ms (   372.76 GFLOPS  186.4|372.8   GB/s) ['data']
*** CLANG     11 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3270.77us/   594.35ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU    12 E_15625_16_4n5                            arg  2 mem  1.32 GB tm     31.84us/   594.38ms (   376.88 GFLOPS  219.8|376.9   GB/s) ['data']
*** CLANG     13 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3281.21us/   597.66ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU    14 E_15625_16_4n6                            arg  2 mem  1.32 GB tm     32.29us/   597.69ms (   371.66 GFLOPS  247.8|371.7   GB/s) ['data']
*** CLANG     15 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3204.16us/   600.90ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
*** WEBGPU    16 E_15625_16_4n7                            arg  2 mem  1.32 GB tm     32.03us/   600.93ms (   374.63 GFLOPS  281.0|374.6   GB/s) ['data']
*** CLANG     17 copy    1.00M,   CLANG <- WEBGPU          arg  2 mem  1.32 GB tm   3189.50us/   604.12ms (     0.00 GFLOPS    0.3|0.3     GB/s) ['data']
```

- Checked using pdb if fix_bf16 did change the loaded weights. It does not.
  - Later in the day I stumbled into this https://github.com/tinygrad/tinygrad/issues/6909 and tried it
    - Made no difference

- Tried with this model, assuming F32 would solve my issues: https://huggingface.co/Joseph717171/Llama-3.2-3B-Instruct-OQ8_0-F32.EF32.IQ4_K-Q8_0-GGUF/resolve/main/Llama-3.2-3B-Instruct-OF32.EF32.IQ4_K_M.gguf
  - Got into another buffer limit problem `Buffer binding 2 range 3272182336 exceeds `max_*_buffer_binding_size` limit 2147483648`
    - Implemented buffer binding setting, then:

```
Caused by:
  Limit 'max_storage_buffer_binding_size' value 3272182336 is better than allowed 2147483648
```

- Looking through https://github.com/gfx-rs/wgpu that log seems to appear when trying to set limits greater than hardware capability
  - Maybe this could work in better hardware? (TODO)

- Finally tried to update wgpu-py with experimental PR enabling fp16-shaders https://github.com/gfx-rs/wgpu/pull/5701
  - When trying to compile https://github.com/gfx-rs/wgpu-native I stepped into a lot of errors, maybe because trunks from gfx-rs/wgpu and gfx-rs/wgpu-native are not compatible
    - Yes, I merged gfx-rs/wgpu-native into experimental PR first

- As a bonus, we tried https://chat.webllm.ai/
  - I could run models with q4f32 quantization, but not q0* nor q*f16

Next steps:
  - Try to run FP32 https://huggingface.co/Joseph717171/Llama-3.2-3B-Instruct-OQ8_0-F32.EF32.IQ4_K-Q8_0-GGUF/resolve/main/Llama-3.2-3B-Instruct-OF32.EF32.IQ4_K_M.gguf in better hardware
  - Try to compile wgpu-native to test fp16-shader support in wgpu-py

**2025-01-30**

- Successfully ran yolov8 tinygrad webgpu example. Firefox nightly was needed.
- Tried replicating yolov8 tinygrad webgpu with llama3 and hit mem limit errors:

```
wgpu._classes.GPUValidationError: Validation Error

Caused by:
  In wgpuDeviceCreateBuffer
    Buffer size 1021800576 is greater than the maximum buffer size (268435456)
```

- Limits were increased. Now errors with webgpu fp16 support:

```
              ^^^^^^^^^^^^^^^^^^^^^
  File "/home/rodolfo/.local/src/tinygrad/tinygrad/renderer/wgsl.py", line 58, in <lambda>
    (UPat(Ops.BITCAST, name="x"), lambda ctx,x: f"bitcast<{ctx.type_map[x.dtype]}>({ctx[x.src[0]]}{['&0xFF','&0xFFFF','',''][x.dtype.itemsize-1]})"),
                                                           ~~~~~~~~~~~~^^^^^^^^^
KeyError: dtypes.half
```

- Tried adding the wgsl type mapping:

```diff
diff --git a/tinygrad/renderer/wgsl.py b/tinygrad/renderer/wgsl.py
index c00eff41..e5509297 100644
--- a/tinygrad/renderer/wgsl.py
+++ b/tinygrad/renderer/wgsl.py
@@ -48,7 +48,7 @@ class WGSLRenderer(CStyleLanguage):
   code_for_op = {**CStyleLanguage.code_for_op, Ops.WHERE: lambda a,b,c,dtype: f"select({c},{b},{a})"}
   nan = "nan()"
   type_map = { dtypes.float: "f32", dtypes.uchar: "u32", dtypes.ushort: "u32", dtypes.short: "i32",
-              dtypes.char: "i32", dtypes.int32: "i32", dtypes.uint32: "u32", dtypes.bool: "bool" }
+              dtypes.char: "i32", dtypes.int32: "i32", dtypes.uint32: "u32", dtypes.bool: "bool", dtypes.half: "f16" }

   string_rewrite = PatternMatcher([
     (UPat(Ops.CONST, dtype=dtypes.bool, name="x"), lambda ctx,x: "true" if x.arg else "false"),
```

- Now the error is:

```
wgpu._classes.GPUValidationError: Validation Error

Caused by:
  In wgpuDeviceCreateShaderModule

Shader '' parsing error: unknown type: 'f16'
   ┌─ wgsl:29:30
   │
29 │   data0[alu9] = (f32(bitcast<f16>(precast0&0xFFFF)));
   │                              ^^^ unknown type


      unknown type: 'f16'
```

- That brings us to:
  - There's already a PR in place that seeks to add fp16 support for webgpu https://github.com/tinygrad/tinygrad/pull/8653
  - In order to do the above, they want to migrate from wgpu (mozilla's implementation) to dawn (google's implementation) https://github.com/tinygrad/tinygrad/pull/8646
  - Somebody made fp16 work for stable diffusion (still need to go deep on that) https://wpmed92.github.io/stable-diffusion-tinygrad-f16/
    - Tried running it in FF Nightly but I get an error https://bugzilla.mozilla.org/show_bug.cgi?id=1891593
      - So we are out of luck until it's implemented for wgpu or we move to dawn

Next steps: look into dawn implementations

- Tried merging https://github.com/tinygrad/tinygrad/pull/8646 into WIP

```
RuntimeError: Failed to request device: [WGPURequestDeviceStatus_Error] Invalid feature required: Requested feature FeatureName::ShaderF16 is not supported.
    at CreateDeviceInternal (/__w/webgpu-dawn-binaries/webgpu-dawn-binaries/build/_deps/dawn-src/src/dawn/native/Adapter.cpp:326)
```

- My device does not seem to support FP16 with dawn https://github.com/tinygrad/tinygrad/pull/8646#issuecomment-2625682851
  - Is it possible to patch dawn?
  - Maybe try with wgpu experimental implementation?
  - Maybe try to check if llama3 can be run without fp16 (quantize?)

- Gave patching dawn a look. At first glance, I could not find any reference to FP16 support per device.

Next step: check if https://github.com/gfx-rs/wgpu/pull/5701 can be used for tinygrad's webgpu implementation
  - wpmed92 (author of dawn replacement implementation) was already in the issue discussing the feature asking for an ETA: https://github.com/gfx-rs/wgpu/issues/4384
  - Although, FF does not seem to support fp16 https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedFeatures#browser_compatibility