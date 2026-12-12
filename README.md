# camera-pose
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Pose Camera</title>
<meta name="claude:search" content="A pose camera app. You choose a reference photo, copy the pose in front of your camera, and it captures a picture when the pose matches, with green and red lines showing which body parts fit.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#eef1fb;--ink:#17193b;--card:#fff;--accent:#4938d6;--on:#fff}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#12132b;--ink:#eef0ff;--card:#202248;--accent:#b9b0ff;--on:#17193b}}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.4 "Bricolage Grotesque",sans-serif}
main{max-width:720px;margin:auto;padding:16px;display:grid;gap:12px}
h1{margin:0;font-size:2rem}
.row{display:flex;gap:8px;flex-wrap:wrap}
button,.btn{font:inherit;font-weight:700;border:0;border-radius:99px;padding:12px 18px;background:var(--accent);color:var(--on);cursor:pointer;text-decoration:none}
button:disabled{opacity:.4}
canvas,#shot{width:100%;border-radius:16px;background:var(--card)}
#ref{max-height:180px;max-width:100%;justify-self:start;border-radius:12px}
#status{font-size:1.25rem;font-weight:700;min-height:1.4em}
progress{width:100%;height:14px;accent-color:var(--accent)}
input[type=file]{display:none}
[hidden]{display:none!important}
</style>
</head>
<body>
<main>
<h1>Pose Camera</h1>
<div class="row">
  <label class="btn">Choose pose photo<input id="file" type="file" accept="image/*"></label>
  <button id="start" disabled>Start camera</button>
  <button id="flip" disabled>Switch camera</button>
</div>
<img id="ref" alt="Your reference pose" hidden>
<div id="status" aria-live="polite">Loading the pose model…</div>
<progress id="score" max="100" value="0"></progress>
<canvas id="view" width="640" height="480"></canvas>
<div id="result" hidden>
  <img id="shot" alt="Captured photo">
  <div class="row"><a id="save" class="btn" download="pose.jpg">Save photo</a><button id="again">Take another</button></div>
</div>
</main>
<script type="module">
import {PoseLandmarker,FilesetResolver} from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/vision_bundle.mjs";
const $=id=>document.getElementById(id);
const canvas=$("view"),ctx=canvas.getContext("2d"),video=document.createElement("video");
video.playsInline=true;video.muted=true;

const SEGMENTS=[[11,13,"left upper arm"],[13,15,"left forearm"],[12,14,"right upper arm"],[14,16,"right forearm"],
 [23,25,"left thigh"],[25,27,"left shin"],[24,26,"right thigh"],[26,28,"right shin"],[11,12,"shoulders"]];
const SWAP={11:12,12:11,13:14,14:13,15:16,16:15,23:24,24:23,25:26,26:25,27:28,28:27};
const MATCH=85,HOLD=1500;
let imageModel,videoModel,refPose=null,facing="user",held=0,last=0,paused=false,running=false;

try{
  const files=await FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
  const make=runningMode=>PoseLandmarker.createFromOptions(files,{runningMode,numPoses:1,
    baseOptions:{modelAssetPath:"https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task"}});
  imageModel=await make("IMAGE");videoModel=await make("VIDEO");
  $("status").textContent="Choose a full photo of the pose you want to copy.";
}catch(e){$("status").textContent=window.claude?"The pose model cannot load inside a Claude artifact. Host index.html on an https site such as GitHub Pages.":"The pose model did not load. Check your internet and reload.";}

// Convert to pixel points, so the angles are not distorted by image shape
const toPoints=(lm,w,h,mirror)=>lm.map((_,i)=>{
  const p=lm[mirror?(SWAP[i]??i):i];
  return {x:(mirror?1-p.x:p.x)*w,y:p.y*h,v:p.visibility??1};
});
const angle=(p,a,b)=>Math.atan2(p[b].y-p[a].y,p[b].x-p[a].x)*180/Math.PI;

$("file").onchange=async e=>{
  const f=e.target.files[0];if(!f||!imageModel)return;
  refPose=null;$("start").disabled=!running;
  const img=$("ref");img.src=URL.createObjectURL(f);img.hidden=false;
  try{await img.decode();}catch{$("status").textContent="That file could not be opened. Try a JPG or PNG.";return;}
  const found=imageModel.detect(img).landmarks[0];
  const pts=found&&toPoints(found,img.naturalWidth,img.naturalHeight,false);
  if(!pts||!SEGMENTS.slice(0,8).some(([a,b])=>pts[a].v>.5&&pts[b].v>.5)){
    $("status").textContent="No clear body pose found. Try a photo showing arms or legs.";return;}
  refPose=pts;held=0;$("start").disabled=false;
  $("status").textContent=running?"New pose ready. Copy it.":"Pose ready. Tap Start camera.";
};

async function startCamera(){
  video.srcObject?.getTracks().forEach(t=>t.stop());
  try{
    video.srcObject=await navigator.mediaDevices.getUserMedia({video:{facingMode:facing,width:{ideal:1280}}});
    await video.play();
    $("flip").disabled=false;$("start").disabled=true;
    if(!running){running=true;requestAnimationFrame(loop);}
  }catch(e){$("status").textContent=window.claude?"The camera is not available here. Host index.html on an https site such as GitHub Pages.":"Camera blocked. Open this page over https and allow camera access.";}
}
$("start").onclick=startCamera;
// Inside an artifact, plain download links do nothing, so use the downloads capability
if(window.claude?.use)$("save").onclick=async e=>{
  e.preventDefault();
  const data=await(await new Promise(done=>{const i=$("shot"),c=document.createElement("canvas");c.width=i.naturalWidth;c.height=i.naturalHeight;c.getContext("2d").drawImage(i,0,0);c.toBlob(b=>done(new Response(b)),"image/jpeg",.92);})).blob();
  try{(await window.claude.use("downloads"))?.save({filename:"pose.jpg",data}).catch(()=>{});}catch{}
};
$("flip").onclick=()=>{facing=facing==="user"?"environment":"user";held=0;startCamera();};
$("again").onclick=()=>{paused=false;held=0;$("result").hidden=true;canvas.hidden=false;};

function drawFrame(w,h,mirror){
  ctx.save();
  if(mirror){ctx.translate(w,0);ctx.scale(-1,1);}
  ctx.drawImage(video,0,0,w,h);
  ctx.restore();
}

function loop(now){
  requestAnimationFrame(loop);
  const dt=Math.min(now-last,200);
  if(paused||!refPose||video.readyState<2||dt<60)return;
  last=now;
  const w=video.videoWidth,h=video.videoHeight,mirror=facing==="user";
  if(canvas.width!==w){canvas.width=w;canvas.height=h;}
  const found=videoModel.detectForVideo(video,now).landmarks[0];
  drawFrame(w,h,mirror);
  if(!found){held=0;$("score").value=0;$("status").textContent="Step into the frame.";return;}
  const pts=toPoints(found,w,h,mirror);
  let total=0,count=0,worst=null,low=101;
  for(const [a,b,name] of SEGMENTS){
    if(refPose[a].v<.5||refPose[b].v<.5)continue;
    let s=0;
    if(pts[a].v>.5&&pts[b].v>.5){
      let d=Math.abs(angle(pts,a,b)-angle(refPose,a,b));
      if(d>180)d=360-d;
      s=Math.max(0,Math.min(100,100-(d-8)*2));
      ctx.strokeStyle=s>=75?"#2ee67a":"#ff4d6d";ctx.lineWidth=w/100;ctx.lineCap="round";
      ctx.beginPath();ctx.moveTo(pts[a].x,pts[a].y);ctx.lineTo(pts[b].x,pts[b].y);ctx.stroke();
    }
    total+=s;count++;
    if(s<low){low=s;worst=name;}
  }
  const score=Math.round(total/count);
  $("score").value=score;
  if(mirror&&worst)worst=worst.replace(/left|right/,m=>m==="left"?"right":"left");
  // Every part must be reasonably close, not only the average
  if(score>=MATCH&&low>=60){
    held+=dt;
    $("status").textContent=`Hold still… ${Math.ceil((HOLD-held)/500)}`;
    if(held>=HOLD)capture(w,h,mirror);
  }else{
    held=0;
    $("status").textContent=`${score}% match. Adjust your ${worst}.`;
  }
}

function capture(w,h,mirror){
  paused=true;
  drawFrame(w,h,mirror); // clean photo without the skeleton lines
  const url=canvas.toDataURL("image/jpeg",.92);
  $("shot").src=url;$("save").href=url;
  $("result").hidden=false;canvas.hidden=true;
  $("status").textContent="Perfect pose. Photo taken.";
}
</script>
</body>
</html>
