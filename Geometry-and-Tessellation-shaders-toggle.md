IrisExtension allows the shader to disable geometry and tessellation shaders per program. By default all tessellation and geometry shaders follow the Iris behaviour and are enabled by default.

They can be disabled as follows:
```
iext.tessellation.<program>=false
iext.geometry.<program>=false
```

Replace `<program>` with the name of the target program (e.g. `gbuffers_terrain`).