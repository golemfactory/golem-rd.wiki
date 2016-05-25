In general, most renderers supported by Blender can be used with GPU to some degree. Most of them (with two exceptions) support [OpenCL](https://en.wikipedia.org/wiki/OpenCL) and a few additionally support [CUDA](https://en.wikipedia.org/wiki/CUDA).

## Renderers

### Natively supported renderers

* [Cycles](https://www.blender.org/manual/fr/render/cycles/index.html)
  * Default Blender renderer.
  * Supports both CUDA and OpenCL but with some [limitations](https://www.blender.org/manual/fr/render/cycles/gpu_rendering.html) related to limited GPU resources.
  * Comparison of Cycles and other production renderers in terms of both speed and quality can be found [here](http://www.blenderguru.com/articles/render-engine-comparison-cycles-vs-giants/)
* [LuxRender](http://www.luxrender.net/)
  * An official Blender renderer. According to [this page](http://www.luxrender.net/wiki/GPU) it supports GPU rendering using both OpenCL and CUDA, but native implementation offers this feature only as so called hybrid rendering where CPU and GPU computations are mixed.
  * Pure GPU computations are very limited because the whole scene must fit into the GPU memory and is accessible only in development version of the [renderer](http://www.luxrender.net/wiki/GPU#Pure_GPU_Rendering_.28development_versions.29)
  * Description of [GPU Blender configuration](http://www.luxrender.net/wiki/GPU_in_blender)

### Unofficial add-ons

* [Maxwell](http://www.maxwellrender.com/)
  * An unbiased 3D render engine.
  * There is a [GPU prototype](http://blog.maxwellrender.com/news/v3-1-is-around-the-corner/) of the renderer but the most recent updates are more than a year old and there is no information about GPU rendering in last released version of the renderer.
* [Mitsuba](http://www.mitsuba-renderer.org/)
  * Mitsuba is a research-oriented rendering system in the style of [PBRT](http://www.pbrt.org/), from which it derives much inspiration. It is written in portable C++, implements unbiased as well as biased techniques, and contains heavy optimizations targeted towards current CPU architectures.
  * It is an open source solution which provides a rich [API](http://www.mitsuba-renderer.org/api/index.html) but is still a CPU-oriented renderer which scales well when additional computing nodes are considered but **lacks any GPU support**.

### Separate Blender builds
* [OctaneRender](https://home.otoy.com/render/octane-render/)
  * The world’s first and fastest GPU-accelerated, unbiased, physically correct renderer... and so on.
  * Unfortunately it only [supports CUDA](https://home.otoy.com/render/octane-render/faqs/#collapse5) which renders it **virtually useless** when VM context is considered.
* [V-Ray](http://www.chaosgroup.com/en/2/vray_blender.html)
  * V-Ray for Blender is a project of V-Ray integration to Blender combining V-Ray’s flexibility and unprecedented speed with one of the world's most famous open source 3D applications.
  * A special version called [V-Ray RT](http://docs.chaosgroup.com/display/VFBlender/Realtime+Engine) is used to render via GPU although it requires quite powerful hardware.
  * Version 3.3 of the renderer adds a few [GPU improvements](http://www.v-ray.com/features/sp3/)
  * Comparison of [CPU vs GPU](http://blog.boxxtech.com/2014/10/02/gpu-rendering-vs-cpu-rendering-a-method-to-compare-render-times-with-empirical-benchmarks/) rendering.
  * Additional set of [test scenes](http://help.chaosgroup.com/vray/images/stuff/rt_gpu/) rendered with CPU and GPU.
  * Example of [setting up](http://docs.chaosgroup.com/display/VRAY3MAX/Set+Up+V-Ray+RT+GPU) a GPU renderer.

### NVIDIA list of renderers with implemented GPU support

A more or less comprehensive summary of renderers which can take advantage of NVIDIA GPUs can be found [here](http://www.nvidia.com/object/gpu-ray-tracing.html).

### Docker and Virtualization

* Docker provides access to GPU for containers by allowing them to use host's devices, like `/dev/nvidia0`. So it is definitely possible on Linux hosts.
* On Windows docker run inside VirtualBox. To have a change of using a GPU in a container VirtualBox's Linux guest must have direct access to it. The only possible solution for now seems to be PCI passthrough. Support for that in VirtualBox is experimental. And there are also hardware restrictions.