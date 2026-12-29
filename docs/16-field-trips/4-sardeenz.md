# 🐟 Field Trip: Sardeenz

> GPU memory, packed like sardines.

Remember chapter 9, when IT couldn't spare a GPU? Here's the opposite problem: you have GPUs, and too many models. One model per GPU leaves memory stranded, and most models sit idle most of the day.

**Sardeenz** serves more models than fit on your GPUs. It packs models by size into a shared pool of GPU memory, puts idle ones to sleep, and wakes them when a request arrives. Your apps keep calling one OpenAI-compatible endpoint and never see the shuffle: a sleeping model just answers a little slower the first time, instead of failing.

<!-- One model per GPU vs. packed -->
<div style="display:grid; grid-template-columns:1fr 1fr; gap:32px; margin:24px 0; font-size:0.85em;">
  <div>
    <b>One model per GPU</b>
    <div style="display:flex; gap:6px; margin-top:8px;"><div style="flex:1; height:150px; border:2px solid #555; border-radius:6px; display:flex; flex-direction:column-reverse; background:repeating-linear-gradient(45deg,#f2f2f2,#f2f2f2 6px,#e0e0e0 6px,#e0e0e0 12px); overflow:hidden;"><div style="height:70%; background:#73bcf7; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">A</div></div><div style="flex:1; height:150px; border:2px solid #555; border-radius:6px; display:flex; flex-direction:column-reverse; background:repeating-linear-gradient(45deg,#f2f2f2,#f2f2f2 6px,#e0e0e0 6px,#e0e0e0 12px); overflow:hidden;"><div style="height:25%; background:#f4b678; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">B</div></div><div style="flex:1; height:150px; border:2px solid #555; border-radius:6px; display:flex; flex-direction:column-reverse; background:repeating-linear-gradient(45deg,#f2f2f2,#f2f2f2 6px,#e0e0e0 6px,#e0e0e0 12px); overflow:hidden;"><div style="height:40%; background:#a2d9d9; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">C</div></div></div>
    <div style="margin-top:8px;">3 GPUs, 3 models, the striped memory is stranded 🫠<br/>Model D? No room.</div>
  </div>
  <div>
    <b>Sardeenz</b>
    <div style="display:flex; gap:6px; margin-top:8px;"><div style="flex:1; height:150px; border:2px solid #555; border-radius:6px; display:flex; flex-direction:column-reverse; background:repeating-linear-gradient(45deg,#f2f2f2,#f2f2f2 6px,#e0e0e0 6px,#e0e0e0 12px); overflow:hidden;"><div style="height:70%; background:#73bcf7; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">A</div><div style="height:25%; background:#f4b678; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">B</div></div><div style="flex:1; height:150px; border:2px solid #555; border-radius:6px; display:flex; flex-direction:column-reverse; background:repeating-linear-gradient(45deg,#f2f2f2,#f2f2f2 6px,#e0e0e0 6px,#e0e0e0 12px); overflow:hidden;"><div style="height:40%; background:#a2d9d9; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">C</div><div style="height:55%; background:#bde2b9; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">D</div></div><div style="flex:1; height:150px; border:2px solid #555; border-radius:6px; display:flex; flex-direction:column-reverse; background:repeating-linear-gradient(45deg,#f2f2f2,#f2f2f2 6px,#e0e0e0 6px,#e0e0e0 12px); overflow:hidden;"><div style="height:35%; background:#c9b8e8; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">E</div><div style="height:30%; background:#f9e0a2; display:flex; align-items:center; justify-content:center; border-top:1px solid #fff;">F</div></div></div>
    <div style="margin-top:8px; border:1px dashed #999; border-radius:6px; padding:6px;">😴 RAM: <span style="background:#f7c6c6; border-radius:4px; padding:2px 8px; margin-right:4px; opacity:0.6;">G</span><span style="background:#d2d2f7; border-radius:4px; padding:2px 8px; margin-right:4px; opacity:0.6;">H</span><span style="background:#c6f7e0; border-radius:4px; padding:2px 8px; margin-right:4px; opacity:0.6;">I</span> asleep, wake on the next request</div>
    <div style="margin-top:8px;">Same 3 GPUs: 6 models awake, 3 more asleep.</div>
  </div>
</div>

## 🎮 Learn it by playing

Be the foreman of the cannery: keep the orders flowing, nobody waits too long, nothing times out. That's exactly the job Sardeenz does with your models.

<p style="text-align:center; margin:24px 0;">
  <a href="https://sardeenz-the-cannery.vercel.app" target="_blank" style="background:#0066cc; color:#fff; padding:12px 28px; border-radius:24px; text-decoration:none; font-weight:bold;">🐟 Play Sardeenz: The Cannery</a>
</p>

<!-- TODO(video): sardeenz-cannery.mp4 (17 MB) - decide where to host it, then embed:
<video src="./16-field-trips/images/sardeenz-cannery.mp4" controls style="width:100%; border-radius:8px;"></video>
-->

## 🧰 What you get

- One endpoint for language models (`/openai/v1`, vLLM) and predictive models (`/oip/v2`, MLServer)
- A dashboard to deploy models and watch GPU memory and model states live
- A one-command install on OpenShift, about 20 minutes to your first request

<p class="warn">
⚠️ Sardeenz is a fully open source project (Apache 2.0) from Red Hat's AI teams, not a supported Red Hat product.
</p>

## 🔗 Links

- Docs: [rh-aiservices-bu.github.io/school-of-sardeenz](https://rh-aiservices-bu.github.io/school-of-sardeenz/)
- Source: [github.com/rh-aiservices-bu/school-of-sardeenz](https://github.com/rh-aiservices-bu/school-of-sardeenz)
