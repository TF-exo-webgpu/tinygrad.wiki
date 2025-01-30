2025-01-30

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