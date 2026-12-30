# Claude Usage Bubble

A bookmarklet that shows your Claude.ai usage in a small floating bubble.

## Features
- 5-hour and weekly usage with reset times
- Drag to any side, tap to expand, pinch to zoom
- Auto minimizes after 5 seconds or on an outside tap

## Create the bookmark
1. Bookmark any page.
2. Go to Mobile Bookmarks from three dots.
3. Edit the bookmark you just created and set the name to `usage` (or whatever you like).
4. Replace the URL with the code below and save. Avoid editing it again, as the URL may grow more than the character limit and get cut off.

## Code
```
javascript:(function(){if(location.hostname!=="claude.ai"){alert("Please open claude.ai first, then run this bookmark.");return}if(window.__cu2)return;window.__cu2=1;const z="cu2_data",v="cu2_pos",m=t=>{try{return JSON.parse(localStorage.getItem(t))}catch{return null}},x=(t,o)=>{try{localStorage.setItem(t,JSON.stringify(o))}catch{}};let l=m("cu2_zoom")||1,M=0,_=1,r=m(z),a=!1,i,c;const e=document.createElement("div");e.style.cssText="position:fixed;z-index:999999;background:#1f1e1d;color:#fff;border:2px solid #d85a30;box-shadow:0 4px 12px rgba(0,0,0,.4);font:600 16px/1.6 sans-serif;white-space:pre;touch-action:none;user-select:none;-webkit-user-select:none;cursor:pointer;box-sizing:border-box;overflow:hidden",document.body.appendChild(e);const y=t=>t&&t.r*1e3>Date.now(),g=t=>y(t)?t.u+"%":t?"reset":"?",D=t=>{const o=Math.ceil((t.r*1e3-Date.now())/6e4),n=Math.floor(o/1440),p=Math.floor(o%251440/60);return(n?n+"d ":"")+p+"h "+o%2560+"m"},P=t=>new Date(t.r*1e3).toLocaleString([],{weekday:"short",day:"numeric",month:"short",hour:"numeric",minute:"2-digit"}),T=(t,o)=>{e.style.left=Math.max(4,Math.min(t,innerWidth-e.offsetWidth-4))+"px",e.style.top=Math.max(4,Math.min(o,innerHeight-e.offsetHeight-4))+"px"},b=()=>{const t=m(v)||{right:!0,y:80};T(t.right?innerWidth:0,t.y)};let f=!1;const d=()=>{if(f)return;const t=r&&r.f,o=r&&r.s;a?r?e.textContent="5h: "+g(t)+(y(t)?`\nResets in `+D(t):"")+`\n\nWeek: `+g(o)+(y(o)?`\nResets `+P(o):""):e.textContent="Send a message to load usage":e.textContent=g(t),e.style.fontSize=16*l+"px",e.style.padding=a?".9em 1.25em":".75em .9em",e.style.borderRadius=a?"16px":"40px",b()},s=new Map,W=()=>{const[t,o]=[...s.values()];return Math.hypot(t.x-o.x,t.y-o.y)};e.onpointerdown=t=>{clearTimeout(u),e.setPointerCapture(t.pointerId),s.set(t.pointerId,{x:t.clientX,y:t.clientY}),s.size===2?(M=W()||1,_=l,i=null,c=!0):(i={x:t.clientX,y:t.clientY,l:e.offsetLeft,t:e.offsetTop},c=!1)},e.onpointermove=t=>{if(!s.has(t.pointerId))return;if(s.set(t.pointerId,{x:t.clientX,y:t.clientY}),s.size===2){l=Math.max(.7,Math.min(2,_*W()/M)),d();return}if(!i)return;const o=t.clientX-i.x,n=t.clientY-i.y;Math.abs(o)+Math.abs(n)>8&&(c=!0),c&&T(i.l+o,i.t+n)};const k=t=>{s.delete(t.pointerId),i&&c&&(x(v,{right:e.offsetLeft+e.offsetWidth/2>innerWidth/2,y:e.offsetTop}),b()),i=null,s.size||(x("cu2_zoom",l),S())};e.onpointerup=k,e.onpointercancel=k,addEventListener("resize",b),setInterval(()=>{s.size||d()},3e4);let u;const I=()=>({left:e.offsetLeft+"px",top:e.offsetTop+"px",width:e.offsetWidth+"px",height:e.offsetHeight+"px",borderRadius:e.style.borderRadius}),w=t=>{const o=I();a=t,d(),e.animate&&e.animate([o,I()],{duration:320,easing:"cubic-bezier(.22,1,.36,1)"})},S=()=>{clearTimeout(u),a&&(u=setTimeout(()=>{w(!1)},5e3))};e.onclick=t=>{t.preventDefault(),t.stopPropagation(),c||w(!a),c=!1,S()},document.addEventListener("pointerdown",t=>{a&&!e.contains(t.target)&&(clearTimeout(u),w(!1))},!0),["pointerdown","pointerup","mousedown","mouseup","touchstart","touchend"].forEach(t=>e.addEventListener(t,o=>o.stopPropagation()));const R=()=>{if(f)return;if(!e.animate){d();return}const t=e.offsetWidth,o=e.offsetHeight;f=!0;const n=document.createElement("div");n.style.cssText="position:absolute;left:50%;top:50%;width:1.4em;height:1.4em;margin:-.7em 0 0 -.7em;box-sizing:border-box;border-radius:50%;border:3px solid #555;border-top-color:#d85a30",e.style.width=t+"px",e.style.height=o+"px",e.style.color="transparent",e.appendChild(n),n.animate([{transform:"rotate(0deg)"},{transform:"rotate(360deg)"}],{duration:500}),setTimeout(()=>{f=!1,n.remove(),e.style.width=e.style.height="",e.style.color="#fff",d()},500)},E=t=>t&&typeof t.resets_at=="number"?{u:Math.min(100,Math.round((t.utilization>1?t.utilization/100:t.utilization||0)*100)),r:t.resets_at}:null,L=t=>{if(t.startsWith("data:"))try{const o=JSON.parse(t.slice(5)),n=(o.message_limit||o).windows;if(!n)return;r={f:E(n["5h"]||n["5H"]),s:E(n["7d"]||n["7D"])},x(z,r)}catch{}},H=window.fetch.bind(window);window.fetch=async(...t)=>{const o=await H(...t),n=typeof t[0]=="string"?t[0]:t[0]&&(t[0].url||t[0].href)||"";return/\/chat_conversations\/[^/]+\/(retry_)?completion/.test(n)&&(async()=>{try{const p=o.clone().body.getReader(),X=new TextDecoder;let h="";for(;;){const{done:Y,value:J}=await p.read();if(Y)break;h+=X.decode(J,{stream:!0});const C=h.split(`\n`);h=C.pop(),C.forEach(L)}L(h),R()}catch{}})(),o},d()})();
```

## Usage
1. Open claude.ai.
2. **Mobile (Android Chrome):** type `usage` (or whatever you have set) in the address bar and tap the bookmark suggestion.
   **Laptop:** click the bookmark in the bookmarks bar.
3. Send a message to load the numbers.

Run it again after refreshing the page.

## Note
Unofficial and not affiliated with Anthropic. It reads undocumented data from claude.ai, so it may stop working at any time. Use at your own discretion.

## Screenshots
<table align="center">
  <tr>
    <th>Minimized</th>
    <th></th>
    <th>Expanded</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/Minimized.png" alt="Minimized" width="260"></td>
    <td align="center">&nbsp;&nbsp;-->&nbsp;&nbsp;<br><sub>Click the bubble<br>to expand</sub></td>
    <td align="center"><img src="assets/Expanded.png" alt="Expanded" width="260"></td>
  </tr>
</table>
