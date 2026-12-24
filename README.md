<!DOCTYPE html>
<html lang="pt-BR">
<head>
<script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function(){'use strict';var k=typeof Object.defineProperties=="function"?Object.defineProperty:function(a,b,d){if(a==Array.prototype||a==Object.prototype)return a;a[b]=d.value;return a};function m(a){a=["object"==typeof globalThis&&globalThis,a,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var b=0;b<a.length;++b){var d=a[b];if(d&&d.Math==Math)return d}throw Error("Cannot find global object");}var q=m(this);
function r(a,b){if(b)a:{var d=q;a=a.split(".");for(var c=0;c<a.length-1;c++){var e=a[c];if(!(e in d))break a;d=d[e]}a=a[a.length-1];c=d[a];b=b(c);b!=c&&b!=null&&k(d,a,{configurable:!0,writable:!0,value:b})}}function t(a){function b(c){return a.next(c)}function d(c){return a.throw(c)}return new Promise(function(c,e){function f(g){g.done?c(g.value):Promise.resolve(g.value).then(b,d).then(f,e)}f(a.next())})}function u(a){return t(a())}
r("Object.values",function(a){return a?a:function(b){var d=[],c;for(c in b)Object.prototype.hasOwnProperty.call(b,c)&&d.push(b[c]);return d}});r("Array.prototype.includes",function(a){return a?a:function(b,d){var c=this;c instanceof String&&(c=String(c));var e=c.length;d=d||0;for(d<0&&(d=Math.max(d+e,0));d<e;d++){var f=c[d];if(f===b||Object.is(f,b))return!0}return!1}});/*

 MIT License

 Copyright (c) 2017-2023 W.Y.

 Permission is hereby granted, free of charge, to any person obtaining a copy
 of this software and associated documentation files (the "Software"), to deal
 in the Software without restriction, including without limitation the rights
 to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 copies of the Software, and to permit persons to whom the Software is
 furnished to do so, subject to the following conditions:

 The above copyright notice and this permission notice shall be included in
 all copies or substantial portions of the Software.

 THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 SOFTWARE.

*/
function v(a,b){var d=a.style;b.backgroundColor&&(d.backgroundColor=b.backgroundColor);b.width&&(d.width=`${b.width}px`);b.height&&(d.height=`${b.height}px`);var c=b.style;c!=null&&Object.keys(c).forEach(e=>{d[e]=c[e]})};var aa=(()=>{var a=0;return()=>{a+=1;return`u${`0000${(Math.random()*1679616<<0).toString(36)}`.slice(-4)}${a}`}})();function w(a){var b=[];for(let d=0,c=a.length;d<c;d++)b.push(a[d]);return b}let y=null;function z(a={}){return y?y:a.u?y=a.u:y=w(window.getComputedStyle(document.documentElement))}function A(a,b){return(a=(a.ownerDocument.defaultView||window).getComputedStyle(a).getPropertyValue(b))?parseFloat(a.replace("px","")):0}
function B(a,b={}){var d;if(!(d=b.width)){d=A(a,"border-left-width");var c=A(a,"border-right-width");d=a.clientWidth+d+c}(b=b.height)||(b=A(a,"border-top-width"),c=A(a,"border-bottom-width"),b=a.clientHeight+b+c);return{width:d,height:b}}function C(a){return new Promise((b,d)=>{var c=new Image;c.onload=()=>{c.decode().then(()=>{requestAnimationFrame(()=>b(c))})};c.onerror=d;c.crossOrigin="anonymous";c.decoding="async";c.src=a})}
function ba(a){return u(function*(){return Promise.resolve().then(()=>(new XMLSerializer).serializeToString(a)).then(encodeURIComponent).then(b=>`data:image/svg+xml;charset=utf-8,${b}`)})}
function ca(a,b,d){return u(function*(){var c=document.createElementNS("http://www.w3.org/2000/svg","svg"),e=document.createElementNS("http://www.w3.org/2000/svg","foreignObject");c.setAttribute("width",`${b}`);c.setAttribute("height",`${d}`);c.setAttribute("viewBox",`0 0 ${b} ${d}`);e.setAttribute("width","100%");e.setAttribute("height","100%");e.setAttribute("x","0");e.setAttribute("y","0");e.setAttribute("externalResourcesRequired","true");c.appendChild(e);e.appendChild(a);return ba(c)})}
var D=(a,b)=>{if(a instanceof b)return!0;a=Object.getPrototypeOf(a);return a===null?!1:a.constructor.name===b.name||D(a,b)};function da(a,b){return z(b).map(d=>{var c=a.getPropertyValue(d),e=a.getPropertyPriority(d);return`${d}: ${c}${e?" !important":""};`}).join(" ")}
function E(a,b,d,c){a=window.getComputedStyle(a,d);var e=a.getPropertyValue("content");if(e!==""&&e!=="none"){var f=aa();try{b.className=`${b.className} ${f}`}catch(h){return}e=document.createElement("style");var g=e.appendChild;d=`.${f}:${d}`;a.cssText?(c=a.getPropertyValue("content"),c=`${a.cssText} content: '${c.replace(/'|"/g,"")}';`):c=da(a,c);g.call(e,document.createTextNode(`${d}{${c}}`));b.appendChild(e)}};function F(a){return a.search(/^(data:)/)!==-1}function G(a,b,d){return u(function*(){var c=yield fetch(a,b);if(c.status===404)throw Error(`Resource "${c.url}" not found`);var e=yield c.blob();return new Promise((f,g)=>{var h=new FileReader;h.onerror=g;h.onloadend=()=>{try{f(d({v:c,result:h.result}))}catch(l){g(l)}};h.readAsDataURL(e)})})}const H={};function ea(a,b,d){var c=a.replace(/\?.*/,"");d&&(c=a);/ttf|otf|eot|woff2?/i.test(c)&&(c=c.replace(/.*\//,""));return b?`[${b}]${c}`:c}
function I(a,b,d){return u(function*(){var c=ea(a,b,d.F);if(H[c]!=null)return H[c];d.B&&(a+=(/\?/.test(a)?"&":"?")+(new Date).getTime());try{let f=yield G(a,d.l,({v:g,result:h})=>{b||(b=g.headers.get("Content-Type")||"");return h.split(/,/)[1]});var e=`data:${b};base64,${f}`}catch(f){e=d.o||""}return H[c]=e})};const J={R:"application/font-woff",S:"application/font-woff",O:"application/font-truetype",C:"application/vnd.ms-fontobject",J:"image/png",H:"image/jpeg",G:"image/jpeg",D:"image/gif",N:"image/tiff",M:"image/svg+xml",P:"image/webp"};function K(a){return(a=/\.([^./]*?)$/g.exec(a))?a[1]:""};function fa(a){return u(function*(){var b=a.toDataURL();return b==="data:,"?a.cloneNode(!1):C(b)})}function ha(a,b){return u(function*(){if(a.currentSrc){var d=document.createElement("canvas");let c=d.getContext("2d");d.width=a.clientWidth;d.height=a.clientHeight;c==null||c.drawImage(a,0,0,d.width,d.height);d=d.toDataURL();return C(d)}d=a.poster;d=yield I(d,J[K(d).toLowerCase()]||"",b);return C(d)})}
function ia(a,b){return u(function*(){try{let d;if(a==null?0:(d=a.contentDocument)==null?0:d.body)return yield L(a.contentDocument.body,b,!0)}catch(d){}return a.cloneNode(!1)})}function ja(a,b){return u(function*(){return D(a,HTMLCanvasElement)?fa(a):D(a,HTMLVideoElement)?ha(a,b):D(a,HTMLIFrameElement)?ia(a,b):a.cloneNode(a.tagName!=null&&a.tagName.toUpperCase()==="SVG")})}
function ka(a,b,d){return u(function*(){if(b.tagName!=null&&b.tagName.toUpperCase()==="SVG")return b;var c=[];if(a.tagName!=null&&a.tagName.toUpperCase()==="SLOT"&&a.assignedNodes)c=w(a.assignedNodes());else{let e;if(D(a,HTMLIFrameElement)&&((e=a.contentDocument)==null?0:e.body))c=w(a.contentDocument.body.childNodes);else{let f;c=w(((f=a.shadowRoot)!=null?f:a).childNodes)}}if(c.length===0||D(a,HTMLVideoElement))return b;yield c.reduce((e,f)=>e.then(()=>L(f,d)).then(g=>{g&&b.appendChild(g)}),Promise.resolve());
return b})}function la(a,b,d){var c=b.style;if(c){var e=window.getComputedStyle(a);e.cssText?(c.cssText=e.cssText,c.transformOrigin=e.transformOrigin):z(d).forEach(f=>{var g=e.getPropertyValue(f);f==="font-size"&&g.endsWith("px")&&(g=`${Math.floor(parseFloat(g.substring(0,g.length-2)))-.1}px`);D(a,HTMLIFrameElement)&&f==="display"&&g==="inline"&&(g="block");f==="d"&&b.getAttribute("d")&&(g=`path(${b.getAttribute("d")})`);c.setProperty(f,g,e.getPropertyPriority(f))})}}
function ma(a,b){D(a,HTMLSelectElement)&&(b=Array.from(b.children).find(d=>a.value===d.getAttribute("value")))&&b.setAttribute("selected","")}
function na(a,b){return u(function*(){var d=a.querySelectorAll?a.querySelectorAll("use"):[];if(d.length===0)return a;var c={};for(var e=0;e<d.length;e++){var f=d[e].getAttribute("xlink:href");if(f){let g=document.querySelector(f);a.querySelector(f)||!g||c[f]||(c[f]=yield L(g,b,!0))}}d=Object.values(c);if(d.length){c=document.createElementNS("http://www.w3.org/1999/xhtml","svg");c.setAttribute("xmlns","http://www.w3.org/1999/xhtml");c.style.position="absolute";c.style.width="0";c.style.height="0";
c.style.overflow="hidden";c.style.display="none";e=document.createElementNS("http://www.w3.org/1999/xhtml","defs");c.appendChild(e);for(f=0;f<d.length;f++)e.appendChild(d[f]);a.appendChild(c)}return a})}
function L(a,b,d){return u(function*(){return d||!b.filter||b.filter(a)?Promise.resolve(a).then(c=>ja(c,b)).then(c=>ka(a,c,b)).then(c=>{D(c,Element)&&(la(a,c,b),E(a,c,":before",b),E(a,c,":after",b),D(a,HTMLTextAreaElement)&&(c.textContent=a.value),D(a,HTMLInputElement)&&c.setAttribute("value",a.value),ma(a,c));return c}).then(c=>na(c,b)):null})};const M=/url\((['"]?)([^'"]+?)\1\)/g,oa=/url\([^)]+\)\s*format\((["']?)([^"']+)\1\)/g,pa=/src:\s*(?:url\([^)]+\)\s*format\([^)]+\)[,;]\s*)+/g;function qa(a){var b=[];a.replace(M,(d,c,e)=>{b.push(e);return d});return b.filter(d=>!F(d))}
function ra(a,b,d,c){return u(function*(){try{let e=d?(new URL(b,d||void 0)).toString():b,f;f=yield I(e,J[K(b).toLowerCase()]||"",c);return a.replace(new RegExp(`(url\\(['"]?)(${b.replace(/([.*+?^${}()|\[\]\/\\])/g,"\\$1")})(['"]?\\))`,"g"),`$1${f}$3`)}catch(e){}return a})}function sa(a,{K:b}){return b?a.replace(pa,d=>{for(;;){let [c,,e]=oa.exec(d)||[];if(!e)return"";if(e===b)return`src: ${c};`}}):a}
function N(a,b,d){return u(function*(){if(a.search(M)===-1)return a;var c=sa(a,d);return qa(c).reduce((e,f)=>e.then(g=>ra(g,f,b,d)),Promise.resolve(c))})};function O(a,b,d){return u(function*(){var c,e=(c=b.style)==null?void 0:c.getPropertyValue(a);return e?(c=yield N(e,null,d),b.style.setProperty(a,c,b.style.getPropertyPriority(a)),!0):!1})}function ta(a,b){return u(function*(){(yield O("background",a,b))||(yield O("background-image",a,b));(yield O("mask",a,b))||(yield O("-webkit-mask",a,b))||(yield O("mask-image",a,b))||(yield O("-webkit-mask-image",a,b))})}
function ua(a,b){return u(function*(){var d=D(a,HTMLImageElement);if(d&&!F(a.src)||D(a,SVGImageElement)&&!F(a.href.baseVal)){var c=d?a.src:a.href.baseVal,e=yield I(c,J[K(c).toLowerCase()]||"",b);yield new Promise((f,g)=>{a.onload=f;a.onerror=b.h?(...h)=>{try{f(b.h(...h))}catch(l){g(l)}}:g;a.decode&&(a.decode=f);a.loading==="lazy"&&(a.loading="eager");d?(a.srcset="",a.src=e):a.href.baseVal=e})}})}
function va(a,b){return u(function*(){var d=w(a.childNodes).map(c=>P(c,b));yield Promise.all(d).then(()=>a)})}function P(a,b){return u(function*(){D(a,Element)&&(yield ta(a,b),yield ua(a,b),yield va(a,b))})};const Q={};function R(a){return u(function*(){var b=Q[a];if(b!=null)return b;b=yield(yield fetch(a)).text();b={url:a,cssText:b};return Q[a]=b})}function S(a,b){return u(function*(){var d=a.cssText,c=/url\(["']?([^"')]+)["']?\)/g,e=(d.match(/url\([^)]+\)/g)||[]).map(f=>u(function*(){var g=f.replace(c,"$1");g.startsWith("https://")||(g=(new URL(g,a.url)).href);return G(g,b.l,({result:h})=>{d=d.replace(f,`url(${h})`);return[f,h]})}));return Promise.all(e).then(()=>d)})}
function T(a){if(a==null)return[];var b=[];a=a.replace(/(\/\*[\s\S]*?\*\/)/gi,"");for(var d=RegExp("((@.*?keyframes [\\s\\S]*?){([\\s\\S]*?}\\s*?)})","gi");;){var c=d.exec(a);if(c===null)break;b.push(c[0])}a=a.replace(d,"");d=/@import[\s\S]*?url\([^)]*\)[\s\S]*?;/gi;for(c=RegExp("((\\s*?(?:\\/\\*[\\s\\S]*?\\*\\/)?\\s*?@media[\\s\\S]*?){([\\s\\S]*?)}\\s*?})|(([\\s\\S]*?){([\\s\\S]*?)})","gi");;){let e=d.exec(a);if(e===null)if(e=c.exec(a),e===null)break;else d.lastIndex=c.lastIndex;else c.lastIndex=
d.lastIndex;b.push(e[0])}return b}
function wa(a,b){return u(function*(){var d=[],c=[];a.forEach(e=>{if("cssRules"in e)try{w(e.cssRules||[]).forEach((f,g)=>{if(f.type===CSSRule.IMPORT_RULE){let h=g+1;f=R(f.href).then(l=>S(l,b)).then(l=>T(l).forEach(p=>{try{e.insertRule(p,p.startsWith("@import")?h+=1:e.cssRules.length)}catch(x){}})).catch(()=>{});c.push(f)}})}catch(f){let g=a.find(h=>h.href==null)||document.styleSheets[0];e.href!=null&&c.push(R(e.href).then(h=>S(h,b)).then(h=>T(h).forEach(l=>{g.insertRule(l,g.cssRules.length)})).catch(()=>
{}))}});return Promise.all(c).then(()=>{a.forEach(e=>{if("cssRules"in e)try{w(e.cssRules||[]).forEach(f=>{d.push(f)})}catch(f){}});return d})})}function xa(a){return a.filter(b=>b.type===CSSRule.FONT_FACE_RULE).filter(b=>b.style.getPropertyValue("src").search(M)!==-1)}function ya(a,b){return u(function*(){if(a.ownerDocument==null)throw Error("Provided element is not within a Document");var d=yield wa(w(a.ownerDocument.styleSheets),b);return xa(d)})}
function za(a){function b(c){(c.style.fontFamily||getComputedStyle(c).fontFamily).split(",").forEach(e=>{d.add(e.trim().replace(/["']/g,""))});Array.from(c.children).forEach(e=>{e instanceof HTMLElement&&b(e)})}var d=new Set;b(a);return d}function Aa(a,b){return u(function*(){var d=yield ya(a,b),c=za(a);return(yield Promise.all(d.filter(e=>c.has(e.style.fontFamily.trim().replace(/["']/g,""))).map(e=>N(e.cssText,e.parentStyleSheet?e.parentStyleSheet.href:null,b)))).join("\n")})}
function Ba(a,b){return u(function*(){var d=b.m!=null?b.m:b.A?null:yield Aa(a,b);if(d){let c=document.createElement("style");c.appendChild(document.createTextNode(d));a.firstChild?a.insertBefore(c,a.firstChild):a.appendChild(c)}})};function Ca(a,b={}){return u(function*(){var {width:d,height:c}=B(a,b),e=yield L(a,b,!0);yield Ba(e,b);yield P(e,b);v(e,b);return yield ca(e,d,c)})}
function Da(a,b={}){return u(function*(){var {width:d,height:c}=B(a,b),e=yield Ca(a,b);e=yield C(e);var f=document.createElement("canvas"),g=f.getContext("2d"),h=b.I||window.devicePixelRatio||1,l=b.j||d,p=b.i||c;f.width=l*h;f.height=p*h;!b.L&&(f.width>16384||f.height>16384)&&(f.width>16384&&f.height>16384?f.width>f.height?(f.height*=16384/f.width,f.width=16384):(f.width*=16384/f.height,f.height=16384):f.width>16384?(f.height*=16384/f.width,f.width=16384):(f.width*=16384/f.height,f.height=16384));
f.style.width=`${l}`;f.style.height=`${p}`;b.backgroundColor&&(g.fillStyle=b.backgroundColor,g.fillRect(0,0,f.width,f.height));g.drawImage(e,0,0,f.width,f.height);return f})}function Ea(a,b={}){return u(function*(){return(yield Da(a,b)).toDataURL()})};const Fa=["gemini.google.com","corp.google.com","proxy.googlers.com"];function V(a){a=Number(a.replace(/px$/,""));return Number.isFinite(a)?a:0}function W(){return document.body.querySelectorAll('[class*="animate"]').length>0}function X(a,b){var d=document.createElement("canvas");d.width=a;d.height=b;return d.toDataURL("image/png")}const Y=X(1,1);
function Z(a,b){return u(function*(){var d=Math.max(b?b.width:a.offsetWidth,1),c=Math.max(b?b.height:a.offsetHeight,1),e=HTMLCanvasElement.prototype.toDataURL;b&&(HTMLCanvasElement.prototype.toDataURL=function(f,g){var h;if(h=this.isConnected&&a.contains(this)){{let n=this.getBoundingClientRect();if(n.width===0||n.height===0)h=!1;else if(window.getComputedStyle(this).position==="fixed")h=n.bottom>0&&n.top<b.height&&n.right>0&&n.left<b.width;else{h=a.getBoundingClientRect();var l=n.top-h.top,p=n.left-
h.left,x=n.right-h.left;h=n.bottom-h.top>b.scrollTop&&l<b.scrollTop+b.height&&x>b.scrollLeft&&p<b.scrollLeft+b.width}}h=!h}return h?"data:,":e.call(this,f,g)});try{let f=window.getComputedStyle(a),g=b?`${V(f.marginTop)-b.scrollTop}px`:void 0,h=b?`${V(f.marginLeft)-b.scrollLeft}px`:void 0,l=`${Math.max(a.offsetWidth,d)}px`,p,x=`${Math.max(a.offsetHeight,c+((p=b==null?void 0:b.scrollTop)!=null?p:0))}px`;return yield Ea(a,Object.assign({},{width:d,height:c,j:d,i:c},b?{style:{width:l,height:x,marginTop:g,
marginLeft:h,marginBlockStart:g,marginInlineStart:h}}:{},{A:!0,filter:n=>{if(n.tagName==="IMG"){let U=n.getAttribute("src");if(!U||U.trim()===""||n.style.display==="none")return!1}return!0},o:Y,h:()=>Y}))}catch(f){return X(d,c)}finally{HTMLCanvasElement.prototype.toDataURL=e}})}
function Ga(){return u(function*(){var a=document.body.offsetWidth,b=document.body.offsetHeight,d=document.body.cloneNode(!0);d.querySelectorAll('[class*="animate"]').forEach(c=>{c.classList.remove(...Array.from(c.classList).filter(e=>e.startsWith("animate")))});d.style.width=`${a}px`;d.style.height=`${b}px`;return d})}
function Ha(a){return u(function*(){var b={width:window.innerWidth||document.documentElement.clientWidth||document.body.offsetWidth,height:window.innerHeight||document.documentElement.clientHeight||document.body.offsetHeight,scrollTop:window.scrollY||document.documentElement.scrollTop||document.body.scrollTop||0,scrollLeft:window.scrollX||document.documentElement.scrollLeft||document.body.scrollLeft||0},d=document.body;if(W()){let c=yield Ga();d=c;document.body.appendChild(c)}b=yield Z(d,b);W()&&
document.body.removeChild(d);window.parent.postMessage({type:"SEND_SCREENSHOT",image:b,topOffset:0},a.origin)})}function Ia(a){return u(function*(){var b={type:"SEND_SCREENSHOT_FOR_DATA_VISUALIZATION",image:yield Z(document.body),topOffset:0};window.parent.postMessage(b,a.origin)})}window.addEventListener("message",a=>u(function*(){if(Fa.some(d=>a.origin.includes(d))){var b=a.data;b&&(b.type==="MAKE_SCREENSHOT"&&(yield Ha(a)),b.type==="MAKE_SCREENSHOT_FOR_DATA_VISUALIZATION"&&(yield Ia(a)))}}));
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3.5-flash-lite","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025","gemini-3-flash-preview","gemini-3.8-flash"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#FFFFFF">
  <title>RotaCar — Caronas, Leilão, Encomendas &amp; Segurança</title>
  <!-- Favicon oficial RotaCar (fundo claro) -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='108 66 296 378'%3E%3Crect x='108' y='66' width='296' height='378' rx='64' fill='%23FFFFFF'/%3E%3Cpath d='M 156 396 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 222 268' fill='none' stroke='%23000000' stroke-width='46' stroke-linecap='butt' stroke-linejoin='round'/%3E%3Cpath d='M 156 370 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 244 268' fill='none' stroke='%23FFFFFF' stroke-width='5' stroke-dasharray='14 14' stroke-linecap='round'/%3E%3Cpath d='M 222 268 C 222 338, 282 396, 356 396' fill='none' stroke='%2310B981' stroke-width='46' stroke-linecap='butt'/%3E%3Cpath d='M 226 290 C 234 344, 286 392, 332 396' fill='none' stroke='%23FFFFFF' stroke-width='5' stroke-dasharray='14 14' stroke-linecap='round'/%3E%3Ccircle cx='156' cy='396' r='34' fill='%23000000'/%3E%3Ccircle cx='222' cy='268' r='30' fill='%23000000'/%3E%3Ccircle cx='356' cy='396' r='34' fill='%2310B981'/%3E%3C/svg%3E">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Leaflet opcional (modo secundário "Pinos por Trecho") -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="">
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin="anonymous"></script>
  <script>
    if (window.tailwind) {
      tailwind.config = {
        theme: {
          extend: {
            fontFamily: { sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'] },
            colors: { gblue: '#1A73E8', emeraldBrand: '#10B981' }
          }
        }
      };
    }
  </script>
  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
      background-color: #F3F4F6;
      color: #000000;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    @keyframes pulseFree {
      0%, 100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.55); transform: scale(1); }
      50% { box-shadow: 0 0 0 8px rgba(16, 185, 129, 0); transform: scale(1.015); }
    }
    .pulse-free { animation: pulseFree 1.8s infinite; }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .fade-in { animation: fadeInUp 0.18s ease-out; }

    /* Isolamento estrito de z-index para todos os containers de mapa */
    .map-shell {
      position: relative;
      isolation: isolate;
      overflow: hidden;
      z-index: 1;
      background: #E8EAED;
    }
    .map-layer-full {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
      z-index: 1;
    }
    .map-overlay-top {
      position: absolute;
      top: 10px;
      left: 10px;
      right: 10px;
      z-index: 15;
      pointer-events: none;
    }
    .map-overlay-top > * { pointer-events: auto; }
    .map-overlay-bottom {
      position: absolute;
      bottom: 10px;
      left: 10px;
      right: 10px;
      z-index: 15;
      pointer-events: none;
    }
    .map-overlay-bottom > * { pointer-events: auto; }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    .btn-tap { transition: transform 0.12s ease, opacity 0.15s ease; }
    .btn-tap:active { transform: scale(0.97); }

    .rc-pin {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 8px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 800;
      white-space: nowrap;
      border: 2px solid #FFFFFF;
      box-shadow: 0 3px 10px rgba(0,0,0,0.28);
      cursor: pointer;
    }

    #toast-container {
      position: fixed;
      top: 74px;
      right: 16px;
      z-index: 1200;
      display: flex;
      flex-direction: column;
      gap: 8px;
      width: min(92vw, 390px);
      pointer-events: none;
    }
    .toast-item { pointer-events: auto; animation: fadeInUp 0.18s ease-out; }

    @media print {
      body * { visibility: hidden !important; }
      #print-area, #print-area * { visibility: visible !important; }
      #print-area {
        display: block !important;
        position: fixed !important;
        inset: 0 !important;
        width: 100% !important;
        padding: 24px !important;
        background: #FFFFFF !important;
        color: #000000 !important;
        z-index: 99999 !important;
      }
      .no-print { display: none !important; }
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, system-ui, -apple-system, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0, 0, 0, 0);white-space:nowrap;border-width:0}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.-right-1{right:-0.25rem}.-top-1{top:-0.25rem}.left-1\/2{left:50%}.left-3{left:0.75rem}.right-0{right:0px}.right-1\.5{right:0.375rem}.right-9{right:2.25rem}.top-0{top:0px}.top-14{top:3.5rem}.top-\[25px\]{top:25px}.bottom-0{bottom:0px}.bottom-20{bottom:5rem}.left-0{left:0px}.right-4{right:1rem}.z-10{z-index:10}.order-1{order:1}.order-2{order:2}.col-span-2{grid-column:span 2 / span 2}.col-span-3{grid-column:span 3 / span 3}.mx-auto{margin-left:auto;margin-right:auto}.my-1{margin-top:0.25rem;margin-bottom:0.25rem}.mb-1{margin-bottom:0.25rem}.mb-2{margin-bottom:0.5rem}.mb-4{margin-bottom:1rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-2{margin-top:0.5rem}.mt-4{margin-top:1rem}.mt-auto{margin-top:auto}.block{display:block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-16{height:4rem}.h-2\.5{height:0.625rem}.h-3\.5{height:0.875rem}.h-56{height:14rem}.h-7{height:1.75rem}.h-9{height:2.25rem}.h-\[18px\]{height:18px}.h-\[320px\]{height:320px}.h-3{height:0.75rem}.h-4{height:1rem}.h-52{height:13rem}.h-8{height:2rem}.max-h-\[760px\]{max-height:760px}.max-h-\[90vh\]{max-height:90vh}.max-h-\[85vh\]{max-height:85vh}.max-h-\[94vh\]{max-height:94vh}.min-h-\[calc\(100vh-96px\)\]{min-height:calc(100vh - 96px)}.min-h-screen{min-height:100vh}.min-h-\[420px\]{min-height:420px}.min-h-\[calc\(100vh-140px\)\]{min-height:calc(100vh - 140px)}.w-2\.5{width:0.625rem}.w-3\.5{width:0.875rem}.w-56{width:14rem}.w-7{width:1.75rem}.w-9{width:2.25rem}.w-full{width:100%}.w-20{width:5rem}.w-3{width:0.75rem}.w-4{width:1rem}.w-8{width:2rem}.min-w-\[18px\]{min-width:18px}.min-w-0{min-width:0px}.max-w-6xl{max-width:72rem}.max-w-\[1440px\]{max-width:1440px}.max-w-5xl{max-width:64rem}.max-w-2xl{max-width:42rem}.max-w-lg{max-width:32rem}.max-w-md{max-width:28rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.-translate-x-1\/2{--tw-translate-x:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.list-inside{list-style-position:inside}.list-decimal{list-style-type:decimal}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.grid-cols-5{grid-template-columns:repeat(5, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1{gap:0.25rem}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-5{gap:1.25rem}.gap-6{gap:1.5rem}.gap-4{gap:1rem}.space-y-0\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.125rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.125rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-1\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.375rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.375rem * var(--tw-space-y-reverse))}.divide-y > :not([hidden]) ~ :not([hidden]){--tw-divide-y-reverse:0;border-top-width:calc(1px * calc(1 - var(--tw-divide-y-reverse)));border-bottom-width:calc(1px * var(--tw-divide-y-reverse))}.self-stretch{align-self:stretch}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.overflow-y-auto{overflow-y:auto}.rounded-2xl{border-radius:1rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-sm{border-radius:0.125rem}.rounded-xl{border-radius:0.75rem}.rounded{border-radius:0.25rem}.rounded-3xl{border-radius:1.5rem}.rounded-t-3xl{border-top-left-radius:1.5rem;border-top-right-radius:1.5rem}.border{border-width:1px}.border-0{border-width:0px}.border-4{border-width:4px}.border-b{border-bottom-width:1px}.border-t{border-top-width:1px}.border-blue-200{--tw-border-opacity:1;border-color:rgb(191 219 254 / var(--tw-border-opacity, 1))}.border-emerald-200{--tw-border-opacity:1;border-color:rgb(167 243 208 / var(--tw-border-opacity, 1))}.border-gray-100{--tw-border-opacity:1;border-color:rgb(243 244 246 / var(--tw-border-opacity, 1))}.border-gray-200{--tw-border-opacity:1;border-color:rgb(229 231 235 / var(--tw-border-opacity, 1))}.border-gray-300{--tw-border-opacity:1;border-color:rgb(209 213 219 / var(--tw-border-opacity, 1))}.border-transparent{border-color:transparent}.border-amber-200{--tw-border-opacity:1;border-color:rgb(253 230 138 / var(--tw-border-opacity, 1))}.border-emerald-300{--tw-border-opacity:1;border-color:rgb(110 231 183 / var(--tw-border-opacity, 1))}.border-red-200{--tw-border-opacity:1;border-color:rgb(254 202 202 / var(--tw-border-opacity, 1))}.border-white{--tw-border-opacity:1;border-color:rgb(255 255 255 / var(--tw-border-opacity, 1))}.bg-\[\#1A73E8\]{--tw-bg-opacity:1;background-color:rgb(26 115 232 / var(--tw-bg-opacity, 1))}.bg-amber-100{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.bg-amber-400{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.bg-black{--tw-bg-opacity:1;background-color:rgb(0 0 0 / var(--tw-bg-opacity, 1))}.bg-blue-100{--tw-bg-opacity:1;background-color:rgb(219 234 254 / var(--tw-bg-opacity, 1))}.bg-blue-50{--tw-bg-opacity:1;background-color:rgb(239 246 255 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-emerald-500{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.bg-gray-100{--tw-bg-opacity:1;background-color:rgb(243 244 246 / var(--tw-bg-opacity, 1))}.bg-gray-200{--tw-bg-opacity:1;background-color:rgb(229 231 235 / var(--tw-bg-opacity, 1))}.bg-gray-50{--tw-bg-opacity:1;background-color:rgb(249 250 251 / var(--tw-bg-opacity, 1))}.bg-transparent{background-color:transparent}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/95{background-color:rgb(255 255 255 / 0.95)}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-black\/50{background-color:rgb(0 0 0 / 0.5)}.bg-black\/60{background-color:rgb(0 0 0 / 0.6)}.bg-red-50{--tw-bg-opacity:1;background-color:rgb(254 242 242 / var(--tw-bg-opacity, 1))}.bg-red-500{--tw-bg-opacity:1;background-color:rgb(239 68 68 / var(--tw-bg-opacity, 1))}.bg-white\/15{background-color:rgb(255 255 255 / 0.15)}.bg-black\/55{background-color:rgb(0 0 0 / 0.55)}.bg-black\/65{background-color:rgb(0 0 0 / 0.65)}.bg-black\/75{background-color:rgb(0 0 0 / 0.75)}.p-0{padding:0px}.p-0\.5{padding:0.125rem}.p-1\.5{padding:0.375rem}.p-3{padding:0.75rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-2\.5{padding:0.625rem}.p-1{padding:0.25rem}.p-2{padding:0.5rem}.p-6{padding:1.5rem}.px-1{padding-left:0.25rem;padding-right:0.25rem}.px-1\.5{padding-left:0.375rem;padding-right:0.375rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-4{padding-left:1rem;padding-right:1rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.py-4{padding-top:1rem;padding-bottom:1rem}.pb-0\.5{padding-bottom:0.125rem}.pb-20{padding-bottom:5rem}.pb-6{padding-bottom:1.5rem}.pl-8{padding-left:2rem}.pr-10{padding-right:2.5rem}.pr-20{padding-right:5rem}.pt-2{padding-top:0.5rem}.pb-3{padding-bottom:0.75rem}.pt-3{padding-top:0.75rem}.pb-2{padding-bottom:0.5rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-\[10px\]{font-size:10px}.text-\[11px\]{font-size:11px}.text-\[22px\]{font-size:22px}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-base{font-size:1rem;line-height:1.5rem}.text-\[9px\]{font-size:9px}.text-4xl{font-size:2.25rem;line-height:2.5rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.leading-none{line-height:1}.tracking-tight{letter-spacing:-0.025em}.text-\[\#1A73E8\]{--tw-text-opacity:1;color:rgb(26 115 232 / var(--tw-text-opacity, 1))}.text-amber-800{--tw-text-opacity:1;color:rgb(146 64 14 / var(--tw-text-opacity, 1))}.text-black{--tw-text-opacity:1;color:rgb(0 0 0 / var(--tw-text-opacity, 1))}.text-blue-700{--tw-text-opacity:1;color:rgb(29 78 216 / var(--tw-text-opacity, 1))}.text-emerald-500{--tw-text-opacity:1;color:rgb(16 185 129 / var(--tw-text-opacity, 1))}.text-emerald-600{--tw-text-opacity:1;color:rgb(5 150 105 / var(--tw-text-opacity, 1))}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-gray-500{--tw-text-opacity:1;color:rgb(107 114 128 / var(--tw-text-opacity, 1))}.text-gray-600{--tw-text-opacity:1;color:rgb(75 85 99 / var(--tw-text-opacity, 1))}.text-gray-700{--tw-text-opacity:1;color:rgb(55 65 81 / var(--tw-text-opacity, 1))}.text-gray-800{--tw-text-opacity:1;color:rgb(31 41 55 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-emerald-400{--tw-text-opacity:1;color:rgb(52 211 153 / var(--tw-text-opacity, 1))}.text-emerald-800{--tw-text-opacity:1;color:rgb(6 95 70 / var(--tw-text-opacity, 1))}.text-emerald-950{--tw-text-opacity:1;color:rgb(2 44 34 / var(--tw-text-opacity, 1))}.text-red-600{--tw-text-opacity:1;color:rgb(220 38 38 / var(--tw-text-opacity, 1))}.accent-black{accent-color:#000}.shadow{--tw-shadow:0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 1px 3px 0 var(--tw-shadow-color), 0 1px 2px -1px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.outline-none{outline:2px solid transparent;outline-offset:2px}.backdrop-blur{--tw-backdrop-blur:blur(8px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.hover\:bg-blue-100:hover{--tw-bg-opacity:1;background-color:rgb(219 234 254 / var(--tw-bg-opacity, 1))}.hover\:bg-blue-50:hover{--tw-bg-opacity:1;background-color:rgb(239 246 255 / var(--tw-bg-opacity, 1))}.hover\:bg-gray-100:hover{--tw-bg-opacity:1;background-color:rgb(243 244 246 / var(--tw-bg-opacity, 1))}.hover\:bg-gray-200:hover{--tw-bg-opacity:1;background-color:rgb(229 231 235 / var(--tw-bg-opacity, 1))}.hover\:bg-gray-50:hover{--tw-bg-opacity:1;background-color:rgb(249 250 251 / var(--tw-bg-opacity, 1))}.hover\:bg-neutral-800:hover{--tw-bg-opacity:1;background-color:rgb(38 38 38 / var(--tw-bg-opacity, 1))}.hover\:underline:hover{-webkit-text-decoration-line:underline;text-decoration-line:underline}.hover\:opacity-85:hover{opacity:0.85}.focus\:border-\[\#1A73E8\]:focus{--tw-border-opacity:1;border-color:rgb(26 115 232 / var(--tw-border-opacity, 1))}.focus\:bg-white:focus{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.peer:checked ~ .peer-checked\:bg-black{--tw-bg-opacity:1;background-color:rgb(0 0 0 / var(--tw-bg-opacity, 1))}.peer:checked ~ .peer-checked\:text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}@media (min-width: 640px){.sm\:col-span-1{grid-column:span 1 / span 1}.sm\:inline{display:inline}.sm\:inline-flex{display:inline-flex}.sm\:h-64{height:16rem}.sm\:h-60{height:15rem}.sm\:w-\[390px\]{width:390px}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-5{grid-template-columns:repeat(5, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-center{align-items:center}.sm\:self-end{align-self:flex-end}.sm\:rounded-3xl{border-radius:1.5rem}.sm\:p-4{padding:1rem}.sm\:p-6{padding:1.5rem}.sm\:p-5{padding:1.25rem}.sm\:px-5{padding-left:1.25rem;padding-right:1.25rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}}@media (min-width: 768px){.md\:col-span-3{grid-column:span 3 / span 3}.md\:col-span-4{grid-column:span 4 / span 4}.md\:col-span-6{grid-column:span 6 / span 6}.md\:col-span-8{grid-column:span 8 / span 8}.md\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.md\:border-b-0{border-bottom-width:0px}.md\:border-r{border-right-width:1px}}@media (min-width: 1024px){.lg\:sticky{position:sticky}.lg\:top-16{top:4rem}.lg\:top-20{top:5rem}.lg\:bottom-6{bottom:1.5rem}.lg\:order-1{order:1}.lg\:order-2{order:2}.lg\:col-span-5{grid-column:span 5 / span 5}.lg\:col-span-7{grid-column:span 7 / span 7}.lg\:col-span-6{grid-column:span 6 / span 6}.lg\:flex{display:flex}.lg\:hidden{display:none}.lg\:h-\[calc\(100vh-96px\)\]{height:calc(100vh - 96px)}.lg\:max-h-\[calc\(100vh-92px\)\]{max-height:calc(100vh - 92px)}.lg\:min-h-\[540px\]{min-height:540px}.lg\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}.lg\:grid-cols-6{grid-template-columns:repeat(6, minmax(0, 1fr))}.lg\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.lg\:border-b-0{border-bottom-width:0px}.lg\:border-l{border-left-width:1px}.lg\:pb-0{padding-bottom:0px}}@media (min-width: 1280px){.xl\:inline-flex{display:inline-flex}}</style>
</head>
<body class="min-h-screen flex flex-col pb-20 lg:pb-0">


  <!-- ===================== HEADER CLARO (z-40) ===================== -->
  <header class="sticky top-0 bg-white border-b border-gray-200 shadow-sm no-print" style="z-index:40;">
    <div class="max-w-[1440px] mx-auto px-3 sm:px-5 h-16 flex items-center justify-between gap-2">
      <!-- Logomarca Oficial RotaCar (fundo claro) -->
      <button type="button" onclick="switchTab('buscar')" class="flex items-center gap-2 shrink-0 hover:opacity-85 transition cursor-pointer bg-transparent border-0 p-0" aria-label="RotaCar">
        <svg width="36" height="36" viewBox="108 66 296 378" xmlns="http://www.w3.org/2000/svg" class="shrink-0 block" aria-hidden="true">
          <path d="M 156 396 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 222 268" fill="none" stroke="#000000" stroke-width="46" stroke-linecap="butt" stroke-linejoin="round"></path>
          <path d="M 156 370 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 244 268" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-dasharray="14 14" stroke-linecap="round"></path>
          <path d="M 222 268 C 222 338, 282 396, 356 396" fill="none" stroke="#10B981" stroke-width="46" stroke-linecap="butt"></path>
          <path d="M 226 290 C 234 344, 286 392, 332 396" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-dasharray="14 14" stroke-linecap="round"></path>
          <circle cx="156" cy="396" r="34" fill="#000000"></circle>
          <circle cx="222" cy="268" r="30" fill="#000000"></circle>
          <circle cx="356" cy="396" r="34" fill="#10B981"></circle>
        </svg>
        <span class="text-[22px] leading-none tracking-tight">
          <span class="font-extrabold text-black">Rota</span><span class="font-extrabold text-emerald-500">Car</span>
        </span>
      </button>

      <!-- Navegação Desktop -->
      <nav class="hidden lg:flex items-center gap-1">
        <button data-tab="buscar" onclick="switchTab('buscar')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition">Buscar</button>
        <button data-tab="leilao" onclick="switchTab('leilao')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition">Leilão</button>
        <button data-tab="publicar" onclick="switchTab('publicar')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition">Publicar</button>
        <button data-tab="encomendas" onclick="switchTab('encomendas')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition">Encomendas</button>
        <button data-tab="viagens" onclick="switchTab('viagens')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition flex items-center gap-1">
          Viagens <span id="badge-viagens" class="hidden text-[10px] px-1.5 py-0.5 rounded-full bg-amber-400 text-black font-extrabold">0</span>
        </button>
        <button data-tab="chat" onclick="switchTab('chat')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition flex items-center gap-1">
          Chat <span id="badge-chat" class="hidden text-[10px] px-1.5 py-0.5 rounded-full bg-blue-100 text-blue-700 font-bold">0</span>
        </button>
        <button data-tab="historico" onclick="switchTab('historico')" class="nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition flex items-center gap-1">
          Histórico <span id="badge-historico" class="text-[10px] px-1.5 py-0.5 rounded-full bg-gray-200 text-black font-bold">0</span>
        </button>

        <div class="relative">
          <button type="button" onclick="toggleDesktopMore(event)" class="px-3 py-1.5 rounded-full text-xs font-semibold text-gray-700 hover:bg-gray-100 flex items-center gap-1">Mais ▾</button>
          <div id="desktop-more-menu" class="hidden absolute right-0 mt-2 w-56 bg-white rounded-2xl shadow-xl border border-gray-200 p-1.5 space-y-0.5" style="z-index:55;">
            <button onclick="closeDesktopMore(); switchTab('motorista')" class="w-full text-left px-3 py-2 rounded-xl text-xs font-semibold hover:bg-gray-100 flex items-center justify-between">
              <span>🚗 Motorista &amp; Pix</span>
              <span id="badge-motorista" class="hidden text-[10px] px-1.5 rounded-full bg-amber-400 text-black font-extrabold">0</span>
            </button>
            <button onclick="closeDesktopMore(); switchTab('pagamentos')" class="w-full text-left px-3 py-2 rounded-xl text-xs font-semibold hover:bg-gray-100">🧾 Pagamentos Pix</button>
            <button onclick="closeDesktopMore(); switchTab('seguranca')" class="w-full text-left px-3 py-2 rounded-xl text-xs font-semibold hover:bg-gray-100">🛡️ Segurança &amp; SOS</button>
            <div class="border-t border-gray-100 my-1"></div>
            <button onclick="closeDesktopMore(); openGMapsConfigModal()" class="w-full text-left px-3 py-2 rounded-xl text-xs font-semibold hover:bg-blue-50 text-[#1A73E8]">🔑 Configurar Google Maps API</button>
            <button onclick="closeDesktopMore(); openUserProfileModal()" class="w-full text-left px-3 py-2 rounded-xl text-xs font-semibold hover:bg-gray-100">👤 Meu Cadastro</button>
            <button onclick="closeDesktopMore(); openBrandModal()" class="w-full text-left px-3 py-2 rounded-xl text-xs font-semibold hover:bg-gray-100">🎨 Marca &amp; Kit GitHub</button>
          </div>
        </div>
      </nav>

      <!-- Ações direita -->
      <div class="flex items-center gap-1.5 shrink-0">
        <button type="button" onclick="openGMapsConfigModal()" class="btn-tap inline-flex items-center gap-1 px-2.5 py-1.5 rounded-full bg-blue-50 hover:bg-blue-100 text-[#1A73E8] border border-blue-200 text-[11px] font-bold" title="Configurar Google Maps API">
          🔑 <span class="hidden sm:inline">API</span>
        </button>
        <button type="button" onclick="openBrandModal()" class="btn-tap hidden xl:inline-flex items-center gap-1 px-2.5 py-1.5 rounded-full bg-gray-100 hover:bg-gray-200 border border-gray-200 text-[11px] font-bold">Marca</button>
        <button type="button" onclick="openNotificationsModal()" title="Central de Notificações" class="btn-tap relative w-9 h-9 rounded-full bg-gray-100 hover:bg-gray-200 border border-gray-200 flex items-center justify-center">
          <span class="text-sm">🔔</span>
          <span id="badge-notif" class="hidden absolute -top-1 -right-1 min-w-[18px] h-[18px] px-1 rounded-full bg-emerald-500 text-white text-[10px] font-extrabold flex items-center justify-center">0</span>
        </button>
        <button type="button" onclick="openUserProfileModal()" class="btn-tap hidden sm:inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-black text-white text-xs font-bold hover:bg-neutral-800">Cadastro</button>
      </div>
    </div>
  </header>

  <div class="bg-black text-white text-[11px] py-1 px-3 text-center no-print">
    <b>Google Maps automático</b> desde a abertura • Janela máxima de <b>±4h</b> • Pagamento exclusivo via <b>Pix direto</b> ou dinheiro (zero cartões).
  </div>

  <!-- ===================== CONTEÚDO PRINCIPAL ===================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto">

    <!-- ABA 1: BUSCAR (GOOGLE MAPS AUTOMÁTICO + JANELA ±4H) -->
    <section id="tab-buscar" class="tab-panel fade-in">
      <div class="grid grid-cols-1 lg:grid-cols-12 min-h-[calc(100vh-96px)]">

        <!-- Lista Esquerda -->
        <div class="lg:col-span-5 p-3 sm:p-4 space-y-3 overflow-y-auto lg:max-h-[calc(100vh-92px)] order-2 lg:order-1">
          <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-200 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <h1 class="font-extrabold text-lg tracking-tight">Para onde vamos?</h1>
              <button type="button" onclick="quickSearch('Acari','Currais Novos')" class="text-[11px] font-bold text-emerald-600 hover:underline">Acari → Currais Novos</button>
            </div>

            <div class="relative space-y-2">
              <div class="relative flex items-center">
                <span class="absolute left-3 w-2.5 h-2.5 rounded-full bg-black"></span>
                <input id="search-origin" type="text" list="cities-list" placeholder="Origem (opcional p/ ver todas)" oninput="applySearch()" class="w-full pl-8 pr-20 py-2.5 rounded-xl bg-gray-100 focus:bg-white border border-transparent focus:border-[#1A73E8] outline-none text-sm font-medium transition">
                <button type="button" onclick="useGPSForSearchOrigin()" class="btn-tap absolute right-9 px-1.5 py-1 rounded-lg bg-blue-50 text-[#1A73E8] border border-blue-200 text-[10px] font-bold" title="Usar meu GPS">📍</button>
              </div>
              <button type="button" onclick="swapSearchCities()" title="Inverter cidades" class="btn-tap absolute right-1.5 top-[25px] z-10 w-7 h-7 rounded-full bg-white border border-gray-300 shadow-sm flex items-center justify-center hover:bg-gray-50 text-xs">⇅</button>
              <div class="relative flex items-center">
                <span class="absolute left-3 w-2.5 h-2.5 rounded-sm bg-emerald-500"></span>
                <input id="search-dest" type="text" list="cities-list" placeholder="Destino (opcional p/ ver todas)" oninput="applySearch()" class="w-full pl-8 pr-10 py-2.5 rounded-xl bg-gray-100 focus:bg-white border border-transparent focus:border-[#1A73E8] outline-none text-sm font-medium transition">
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
              <div>
                <label class="text-[10px] font-bold uppercase text-gray-500">Data</label>
                <input id="search-date" type="date" onchange="applySearch()" class="w-full mt-0.5 px-2.5 py-2 rounded-xl bg-gray-100 text-xs font-bold outline-none">
              </div>
              <div>
                <label class="text-[10px] font-bold uppercase text-gray-500">Hora da busca</label>
                <input id="search-time" type="time" onchange="applySearch()" class="w-full mt-0.5 px-2.5 py-2 rounded-xl bg-gray-100 text-xs font-bold outline-none">
              </div>
              <div class="col-span-2 sm:col-span-1">
                <label class="text-[10px] font-bold uppercase text-gray-500">Janela máx.</label>
                <select id="search-window" onchange="applySearch()" class="w-full mt-0.5 px-2.5 py-2 rounded-xl bg-black text-white text-xs font-bold outline-none">
                  <option value="4" selected="">±4 horas (padrão)</option>
                  <option value="2">±2 horas</option>
                  <option value="1">±1 hora</option>
                </select>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-1.5">
              <button type="button" onclick="setSearchQuickTime('now')" class="px-2 py-1 rounded-full bg-gray-100 hover:bg-gray-200 text-[10px] font-bold">Agora</button>
              <button type="button" onclick="setSearchQuickTime('+1h')" class="px-2 py-1 rounded-full bg-gray-100 hover:bg-gray-200 text-[10px] font-bold">+1h</button>
              <button type="button" onclick="setSearchQuickTime('+2h')" class="px-2 py-1 rounded-full bg-gray-100 hover:bg-gray-200 text-[10px] font-bold">+2h</button>
              <button type="button" onclick="setSearchQuickTime('20:00')" class="px-2 py-1 rounded-full bg-gray-100 hover:bg-gray-200 text-[10px] font-bold">Hoje 20:00</button>
              <button type="button" onclick="setSearchQuickTime('tomorrow07')" class="px-2 py-1 rounded-full bg-gray-100 hover:bg-gray-200 text-[10px] font-bold">Amanhã 07:00</button>
              <button type="button" onclick="quickSearch('','')" class="px-2 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 text-[10px] font-bold">Ver todas</button>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-gray-100">
              <div class="flex flex-wrap gap-1.5">
                <button type="button" id="filter-pix" onclick="toggleFilter('pix')" class="px-2.5 py-1 rounded-full bg-white border border-gray-300 text-[10px] font-bold">⚡ Pix</button>
                <button type="button" id="filter-parcel" onclick="toggleFilter('parcel')" class="px-2.5 py-1 rounded-full bg-white border border-gray-300 text-[10px] font-bold">📦 Encomendas</button>
              </div>
              <label class="flex items-center gap-1.5 text-[10px] font-semibold text-gray-600 cursor-pointer">
                <input id="search-show-outside" type="checkbox" onchange="applySearch()" class="accent-black w-3.5 h-3.5">
                <span>Mostrar fora da janela</span>
              </label>
            </div>
          </div>

          <div id="search-meta" class="bg-white rounded-xl px-3 py-2 border border-gray-200 text-xs font-semibold text-gray-700"></div>
          <div id="search-results" class="space-y-3 pb-6"></div>
        </div>

        <!-- Direita: GOOGLE MAPS REAL AUTOMÁTICO -->
        <div id="home-map-container" class="lg:col-span-7 map-shell h-[320px] lg:h-[calc(100vh-96px)] lg:min-h-[540px] lg:sticky lg:top-16 order-1 lg:order-2 border-b lg:border-b-0 lg:border-l border-gray-200 transition-all">
          <div id="gmaps-js-home" class="map-layer-full hidden"></div>
          <iframe id="gmaps-embed-home" class="map-layer-full" loading="eager" referrerpolicy="no-referrer-when-downgrade" allowfullscreen="" title="Google Maps Automático RotaCar" src="https://maps.google.com/maps?saddr=Caic%C3%B3%2C%20RN%2C%20Brasil&amp;daddr=Currais%20Novos%2C%20RN%2C%20Brasil&amp;hl=pt-BR&amp;t=m&amp;output=embed"></iframe>
          <div id="leaflet-home" class="map-layer-full hidden"></div>

          <div id="home-map-loading" class="hidden absolute top-14 left-1/2 -translate-x-1/2 bg-white/95 border border-gray-200 shadow rounded-full px-3 py-1 text-[10px] font-bold text-[#1A73E8]" style="z-index:16;">
            Carregando rota no Google Maps...
          </div>

          <div class="map-overlay-top flex flex-wrap items-center justify-between gap-1.5">
            <div class="inline-flex items-center bg-white/95 backdrop-blur rounded-full p-0.5 shadow border border-gray-200 text-[10px] font-bold">
              <button type="button" id="btn-engine-gmaps" onclick="setHomeMapMode('google')" class="px-2.5 py-1 rounded-full bg-[#1A73E8] text-white transition">Google Maps</button>
              <button type="button" id="btn-engine-pins" onclick="setHomeMapMode('pins')" class="px-2.5 py-1 rounded-full text-gray-700 hover:bg-gray-100 transition">Pinos por Trecho</button>
            </div>
            <div class="flex items-center gap-1.5">
              <button type="button" id="btn-home-sat" onclick="toggleHomeSatellite()" class="btn-tap bg-white/95 backdrop-blur border border-gray-200 shadow rounded-full px-2.5 py-1 text-[10px] font-bold text-gray-800">Satélite</button>
              <button type="button" onclick="openGMapsConfigModal()" class="btn-tap bg-white/95 backdrop-blur border border-gray-200 shadow rounded-full px-2.5 py-1 text-[10px] font-bold text-[#1A73E8]">🔑 API</button>
              <button type="button" onclick="toggleMobileMapSize()" id="btn-expand-map" class="lg:hidden btn-tap bg-black text-white shadow rounded-full px-2.5 py-1 text-[10px] font-bold">⤢ Expandir</button>
            </div>
          </div>

          <div class="map-overlay-bottom flex flex-col gap-2">
            <div id="map-vehicle-card" class="hidden self-stretch sm:self-end sm:w-[390px] bg-white/98 backdrop-blur rounded-2xl p-3.5 shadow-2xl border border-gray-200 fade-in"></div>
            <div id="map-vehicle-strip" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ABA 2: LEILÃO REVERSO -->
    <section id="tab-leilao" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-5">
          <div class="bg-white rounded-2xl p-5 shadow-sm border border-gray-200">
            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800 text-[10px] font-bold uppercase mb-2">Leilão Reverso</span>
            <h2 class="font-extrabold text-xl tracking-tight">Solicitar Viagem</h2>
            <p class="text-xs text-gray-600 mt-1 mb-4">Motoristas disputam pelo menor preço aproveitando trechos livres.</p>
            <form onsubmit="createAuction(event)" class="space-y-3">
              <div class="grid grid-cols-2 gap-2">
                <div><label class="text-[11px] font-bold text-gray-600">Origem</label><input id="auc-origin" list="cities-list" required="" placeholder="Acari" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-sm font-medium outline-none"></div>
                <div><label class="text-[11px] font-bold text-gray-600">Destino</label><input id="auc-dest" list="cities-list" required="" placeholder="Currais Novos" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-sm font-medium outline-none"></div>
              </div>
              <div class="flex gap-1.5">
                <input id="auc-pickup" list="landmarks-list" placeholder="Ponto exato de embarque (opcional)" class="flex-1 px-3 py-2 rounded-xl bg-gray-100 text-xs outline-none">
                <button type="button" onclick="fillGPSInto('auc-pickup')" class="px-2.5 py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-[11px] font-bold">📍 GPS</button>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <div><label class="text-[11px] font-bold text-gray-600">Assentos</label><select id="auc-pax" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-sm font-semibold"><option value="1">1 assento</option><option value="2">2 assentos</option><option value="3">3 assentos</option></select></div>
                <div><label class="text-[11px] font-bold text-gray-600">Teto máximo (R$)</label><input id="auc-max" type="number" min="5" required="" value="20" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-sm font-bold"></div>
              </div>
              <button type="submit" class="btn-tap w-full bg-black text-white font-bold py-3 rounded-xl text-sm">Publicar no Leilão Reverso</button>
            </form>
          </div>
        </div>
        <div class="lg:col-span-7 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="font-extrabold text-xl tracking-tight">Mural de Disputa ao Vivo</h2>
            <span class="text-[11px] font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-2.5 py-1 rounded-full">Alocação por subtrecho</span>
          </div>
          <div id="auction-list" class="space-y-4"></div>
        </div>
      </div>
    </section>

    <!-- ABA 3: PUBLICAR -->
    <section id="tab-publicar" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-6xl mx-auto space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="flex flex-wrap items-center gap-2 mb-1">
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 text-[10px] font-bold uppercase">Cálculo por Localização + Edição Livre</span>
              <span id="pub-route-method-badge" class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-blue-50 text-[#1A73E8] border border-blue-200 text-[10px] font-bold">Estimativa GPS/Haversine</span>
            </div>
            <h2 class="font-extrabold text-2xl tracking-tight">Cadastrar nova viagem</h2>
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="loadPublishPreset('serido')" class="btn-tap px-3 py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-[11px] font-bold">⚡ Caicó → Acari → C. Novos</button>
            <button type="button" onclick="loadPublishPreset('natal')" class="btn-tap px-3 py-2 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200 text-[11px] font-bold">🏖️ Ponta Negra → Sta. Cruz → Caicó</button>
          </div>
        </div>

        <div id="pub-summary-strip" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5"></div>

        <form onsubmit="submitPublishForm(event)" class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <div class="lg:col-span-7 space-y-4">
            <div class="bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden">
              <div class="px-4 py-2.5 bg-gray-50 border-b border-gray-200 flex flex-wrap items-center justify-between gap-2 text-xs">
                <div class="flex items-center gap-2 font-bold">
                  <span>🗺️ Google Maps da Rota</span>
                  <div class="inline-flex bg-white border rounded-full p-0.5 text-[10px]">
                    <button type="button" id="pub-mode-gmaps" onclick="setPubMapMode('google')" class="px-2 py-0.5 rounded-full bg-[#1A73E8] text-white">Google Maps</button>
                    <button type="button" id="pub-mode-pins" onclick="setPubMapMode('pins')" class="px-2 py-0.5 rounded-full text-gray-600">Ajustar pinos</button>
                  </div>
                </div>
                <div class="flex gap-1.5">
                  <button type="button" onclick="computePublishRouteSmart()" class="btn-tap px-2.5 py-1 rounded-lg bg-[#1A73E8] text-white text-[10px] font-bold">↻ Calcular Rota</button>
                  <a id="pub-gmaps-ext" href="#" target="_blank" rel="noopener" class="px-2.5 py-1 rounded-lg bg-white border border-gray-300 text-[10px] font-bold">Abrir ↗</a>
                </div>
              </div>
              <div class="h-56 sm:h-64 map-shell">
                <div id="gmaps-js-pub" class="map-layer-full hidden"></div>
                <iframe id="gmaps-embed-pub" class="map-layer-full" loading="eager" referrerpolicy="no-referrer-when-downgrade" allowfullscreen="" title="Google Maps Publicar Rota"></iframe>
                <div id="leaflet-pub" class="map-layer-full hidden"></div>
              </div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 bg-white rounded-2xl px-4 py-2.5 border border-gray-200 text-xs">
              <label class="flex items-center gap-2 font-semibold cursor-pointer">
                <input id="pub-propagate-times" type="checkbox" checked="" class="accent-black w-4 h-4">
                <span>Recalcular paradas seguintes ao editar horário</span>
              </label>
              <button type="button" onclick="recalcAllTimes()" class="btn-tap px-3 py-1 rounded-full bg-gray-100 border text-[11px] font-bold">↻ Recalcular horários</button>
            </div>

            <div class="bg-white rounded-2xl p-4 border border-gray-200 shadow-sm space-y-3">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-black"></span><h3 class="font-extrabold text-sm uppercase">Origem</h3></div>
                <button type="button" onclick="activateMapPicker(0)" class="px-2.5 py-1 rounded-lg bg-gray-100 text-[10px] font-bold">📍 Ajustar pino</button>
              </div>
              <div class="flex gap-1.5">
                <input id="pub-origin-loc" list="cities-landmarks-list" required="" oninput="onPublishPointLocChange(0,this.value)" class="flex-1 min-w-0 px-3 py-2.5 rounded-xl bg-gray-100 focus:bg-white border focus:border-[#1A73E8] outline-none text-sm font-medium">
                <button type="button" onclick="useGPSForPublishPoint(0)" class="px-3 py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-xs font-bold">📍 GPS</button>
              </div>
              <div class="grid grid-cols-2 gap-2.5">
                <div><label class="text-[11px] font-bold text-gray-600">Data de partida</label><input id="pub-origin-date" type="date" required="" onchange="onPublishPointTimeEdit(0)" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-xs font-semibold"></div>
                <div><label class="text-[11px] font-bold text-gray-600">Hora de partida</label><input id="pub-origin-time" type="time" required="" onchange="onPublishPointTimeEdit(0)" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-xs font-semibold"></div>
              </div>
            </div>

            <div class="bg-white rounded-2xl p-4 border border-gray-200 shadow-sm space-y-3">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-amber-400"></span><h3 class="font-extrabold text-sm uppercase">Locais intermediários</h3></div>
                <button type="button" onclick="addPublishStop()" class="btn-tap px-3 py-1.5 rounded-full bg-black text-white text-[11px] font-bold">+ Adicionar parada</button>
              </div>
              <div id="pub-stops-list" class="space-y-3"></div>
            </div>

            <div class="bg-white rounded-2xl p-4 border border-gray-200 shadow-sm space-y-3">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-sm bg-emerald-500"></span><h3 class="font-extrabold text-sm uppercase">Destino</h3><span id="pub-dest-badge" class="hidden px-2 py-0.5 rounded-full text-[10px] font-bold bg-blue-50 text-[#1A73E8] border border-blue-200">Manual</span></div>
                <button type="button" id="pub-dest-reset-btn" onclick="resetPointTimeToSuggested('dest')" class="hidden px-2 py-1 rounded-lg bg-blue-50 text-[#1A73E8] border border-blue-200 text-[10px] font-bold">↻ Usar sugerido</button>
              </div>
              <div class="flex gap-1.5">
                <input id="pub-dest-loc" list="cities-landmarks-list" required="" oninput="onPublishPointLocChange('dest',this.value)" class="flex-1 min-w-0 px-3 py-2.5 rounded-xl bg-gray-100 focus:bg-white border focus:border-[#1A73E8] outline-none text-sm font-medium">
                <button type="button" onclick="useGPSForPublishPoint('dest')" class="px-3 py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-xs font-bold">📍 GPS</button>
              </div>
              <div class="grid grid-cols-2 gap-2.5">
                <div><label class="text-[11px] font-bold text-gray-600">Data prevista</label><input id="pub-dest-date" type="date" required="" onchange="onPublishPointTimeEdit('dest')" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-xs font-semibold"></div>
                <div><label class="text-[11px] font-bold text-gray-600">Hora prevista</label><input id="pub-dest-time" type="time" required="" onchange="onPublishPointTimeEdit('dest')" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 text-xs font-semibold"></div>
              </div>
              <div id="pub-dest-suggested-hint" class="text-[11px] text-gray-500"></div>
            </div>

            <div class="bg-white rounded-2xl p-4 border border-gray-200 shadow-sm space-y-3">
              <h3 class="font-extrabold text-sm uppercase">Vagas &amp; Configurações</h3>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="text-[11px] font-bold text-gray-600">Quantidade de vagas disponíveis</label>
                  <select id="pub-seats-select" onchange="onPublishSeatsSelectChange()" class="w-full mt-1 px-3 py-2.5 rounded-xl bg-gray-100 text-xs font-bold">
                    <option value="1">1 passageiro</option>
                    <option value="2">2 passageiros</option>
                    <option value="3" selected="">3 passageiros</option>
                    <option value="4">4 passageiros</option>
                    <option value="more">Mais de 4 passageiros</option>
                  </select>
                </div>
                <div id="pub-seats-custom-wrap" class="hidden">
                  <label class="text-[11px] font-bold text-emerald-700">Quantidade exata (5 a 60)</label>
                  <input id="pub-seats-custom" type="number" min="5" max="60" placeholder="Ex.: 12" oninput="renderPublishAll()" class="w-full mt-1 px-3 py-2.5 rounded-xl bg-emerald-50 border border-emerald-300 text-xs font-extrabold">
                </div>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                <div>
                  <label class="text-[11px] font-bold text-gray-600">Modo de aceite</label>
                  <select id="pub-accept-mode" class="w-full mt-1 px-3 py-2 rounded-xl bg-gray-100 font-semibold">
                    <option value="manual">Manual (aprovar ou recusar Pix)</option>
                    <option value="auto">Automático</option>
                  </select>
                </div>
                <label class="flex items-center gap-2 font-semibold bg-gray-100 px-3 py-2 rounded-xl mt-4 cursor-pointer">
                  <input id="pub-accept-parcels" type="checkbox" checked="" class="accent-black">
                  <span>Aceitar encomendas</span>
                </label>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="bg-white rounded-2xl p-4 sm:p-5 border border-gray-200 shadow-sm space-y-4 lg:sticky lg:top-20">
              <div class="flex items-center justify-between gap-2">
                <h3 class="font-extrabold text-base">Preços &amp; Subtrechos</h3>
                <button type="button" onclick="recalcAllPrices()" class="px-2.5 py-1 rounded-full bg-gray-100 border text-[10px] font-bold">↻ Recalcular preços</button>
              </div>
              <details class="rounded-xl border border-gray-200 bg-gray-50 overflow-hidden">
                <summary class="px-3 py-2 text-xs font-extrabold cursor-pointer">⚙️ Parâmetros de cálculo</summary>
                <div class="p-3 border-t bg-white space-y-2 text-[11px]">
                  <div class="grid grid-cols-3 gap-1.5 font-bold">
                    <button type="button" onclick="applyTariffProfile('eco')" id="prof-eco" class="py-1.5 rounded-lg border">Econômico</button>
                    <button type="button" onclick="applyTariffProfile('std')" id="prof-std" class="py-1.5 rounded-lg border bg-black text-white">Padrão RotaCar</button>
                    <button type="button" onclick="applyTariffProfile('comf')" id="prof-comf" class="py-1.5 rounded-lg border">Conforto</button>
                  </div>
                  <div class="grid grid-cols-2 gap-2">
                    <div><label class="font-bold text-gray-600">Tarifa base</label><input id="param-base" type="number" step="0.5" value="4" oninput="onParamChange()" class="w-full px-2 py-1 rounded bg-gray-100 font-bold"></div>
                    <div><label class="font-bold text-gray-600">R$/km</label><input id="param-km" type="number" step="0.01" value="0.30" oninput="onParamChange()" class="w-full px-2 py-1 rounded bg-gray-100 font-bold"></div>
                    <div><label class="font-bold text-gray-600">Pedágio</label><input id="param-toll" type="number" step="0.5" value="0" oninput="onParamChange()" class="w-full px-2 py-1 rounded bg-gray-100 font-bold"></div>
                    <div><label class="font-bold text-gray-600">Buffer (min)</label><input id="param-buffer" type="number" value="5" oninput="onParamChange(true)" class="w-full px-2 py-1 rounded bg-gray-100 font-bold"></div>
                    <div><label class="font-bold text-gray-600">Consumo km/L</label><input id="param-kml" type="number" step="0.5" value="11" oninput="onParamChange()" class="w-full px-2 py-1 rounded bg-gray-100 font-bold"></div>
                    <div><label class="font-bold text-gray-600">Combustível</label><input id="param-fuel" type="number" step="0.05" value="6.19" oninput="onParamChange()" class="w-full px-2 py-1 rounded bg-gray-100 font-bold"></div>
                  </div>
                </div>
              </details>
              <div id="pub-validation-box" class="hidden rounded-xl p-3 text-xs font-semibold border"></div>
              <div id="pub-segments-preview" class="space-y-2"></div>
              <div class="rounded-2xl p-3.5 bg-gray-50 border space-y-1.5">
                <div class="flex items-center justify-between gap-2">
                  <div><div class="text-xs font-extrabold">Valor total</div><div id="pub-total-suggested-hint" class="text-[10px] text-gray-500"></div></div>
                  <div class="flex items-center gap-1"><span class="text-xs font-bold">R$</span><input id="pub-total-price-input" type="number" min="1" oninput="onTotalPriceManualEdit(this.value)" class="w-20 px-2 py-1.5 rounded-xl bg-white border text-sm font-extrabold text-right"></div>
                </div>
                <div class="flex justify-between text-[10px]">
                  <label class="flex items-center gap-1 cursor-pointer"><input id="pub-redistribute-total" type="checkbox" checked="" class="accent-black"><span>Redistribuir nos trechos</span></label>
                  <button type="button" id="pub-total-reset-btn" onclick="resetTotalPriceOverride()" class="hidden text-[#1A73E8] font-bold">↻ Restaurar</button>
                </div>
              </div>
              <div id="pub-finance-box" class="rounded-2xl p-3 bg-emerald-50 border border-emerald-200 text-xs space-y-1"></div>
              <button type="submit" class="btn-tap w-full py-3.5 rounded-xl bg-black text-white text-sm font-extrabold">Publicar Carona &amp; Ver no Google Maps</button>
            </div>
          </div>
        </form>
      </div>
    </section>

    <!-- ABA 4: ENCOMENDAS -->
    <section id="tab-encomendas" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-6 space-y-4">
          <div class="bg-white rounded-2xl p-5 shadow-sm border border-gray-200 space-y-4">
            <div><span class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-blue-50 text-[#1A73E8] border border-blue-200 text-[10px] font-bold uppercase mb-1">📦 Envio Expresso</span><h2 class="font-extrabold text-xl">Enviar Encomenda</h2></div>
            <form onsubmit="createParcel(event)" class="space-y-3">
              <div><label class="text-[11px] font-bold text-gray-600">Viagem com porta-malas</label><select id="par-ride-id" onchange="renderParcelDriverPixPreview();updateParcelMap();" class="w-full mt-1 px-3 py-2.5 rounded-xl bg-gray-100 text-xs font-bold"></select></div>
              <div class="grid grid-cols-2 gap-2"><select id="par-origin" onchange="updateParcelMap()" class="px-3 py-2 rounded-xl bg-gray-100 text-xs font-semibold"></select><select id="par-dest" onchange="updateParcelMap()" class="px-3 py-2 rounded-xl bg-gray-100 text-xs font-semibold"></select></div>
              <div class="grid grid-cols-3 gap-2">
                <label class="cursor-pointer"><input type="radio" name="par-size" value="P" checked="" onchange="updateParcelPriceUI()" class="peer sr-only"><div class="p-2.5 rounded-xl border bg-gray-100 peer-checked:bg-black peer-checked:text-white text-center font-extrabold text-xs">P · até 2kg</div></label>
                <label class="cursor-pointer"><input type="radio" name="par-size" value="M" onchange="updateParcelPriceUI()" class="peer sr-only"><div class="p-2.5 rounded-xl border bg-gray-100 peer-checked:bg-black peer-checked:text-white text-center font-extrabold text-xs">M · até 8kg</div></label>
                <label class="cursor-pointer"><input type="radio" name="par-size" value="G" onchange="updateParcelPriceUI()" class="peer sr-only"><div class="p-2.5 rounded-xl border bg-gray-100 peer-checked:bg-black peer-checked:text-white text-center font-extrabold text-xs">G · até 20kg</div></label>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <input id="par-sender-name" required="" placeholder="Remetente" class="px-3 py-2 rounded-xl bg-gray-100 text-xs">
                <input id="par-rec-name" required="" placeholder="Destinatário" class="px-3 py-2 rounded-xl bg-gray-100 text-xs">
              </div>
              <input id="par-desc" required="" placeholder="Descrição do conteúdo" class="w-full px-3 py-2 rounded-xl bg-gray-100 text-xs">
              <div id="par-driver-pix-box"></div>
              <div class="flex items-center justify-between bg-gray-100 rounded-xl p-3"><span class="text-xs font-bold text-gray-600">Valor Pix</span><span id="par-price-display" class="text-lg font-extrabold text-emerald-600">R$ 15,00</span></div>
              <label class="flex items-start gap-2 p-3 rounded-xl bg-amber-50 border border-amber-200 text-[11px]"><input type="checkbox" required="" class="mt-0.5 accent-black"><span>Declaro que a encomenda não contém itens proibidos ou inflamáveis.</span></label>
              <button type="submit" class="btn-tap w-full bg-black text-white font-bold py-3 rounded-xl text-sm">Solicitar Envio via Pix</button>
            </form>
          </div>
        </div>
        <div class="lg:col-span-6 space-y-4">
          <div class="bg-white rounded-2xl border overflow-hidden shadow-sm">
            <div class="px-3 py-2 bg-gray-50 border-b text-xs font-bold flex justify-between items-center">
              <span>🗺️ Rota da Encomenda (Google Maps)</span>
              <a id="par-gmaps-ext" href="#" target="_blank" rel="noopener" class="text-[#1A73E8] text-[10px]">Abrir ↗</a>
            </div>
            <div class="h-56 map-shell"><iframe id="gmaps-embed-parcel" class="map-layer-full" loading="eager" referrerpolicy="no-referrer-when-downgrade" allowfullscreen="" title="Google Maps Encomenda"></iframe></div>
          </div>
          <div class="bg-white rounded-2xl p-3 border"><input id="par-track-search" type="text" oninput="renderParcels()" placeholder="Rastrear código RC-..." class="w-full px-3 py-2 rounded-xl bg-gray-100 text-xs font-mono font-semibold"></div>
          <div id="parcel-list" class="space-y-3"></div>
        </div>
      </div>
    </section>

    <!-- ABA 5: VIAGENS -->
    <section id="tab-viagens" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-5xl mx-auto space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div><h2 class="font-extrabold text-2xl">Viagens &amp; Aprovações Pix</h2><p class="text-xs text-gray-600">Aprove reservas Pix com notificação multicanal ou recuse com estorno imediato obrigatório.</p></div>
          <div class="flex bg-white p-1 rounded-full border border-gray-200">
            <button id="trips-role-pax" onclick="setTripsRole('passenger')" class="px-4 py-1.5 rounded-full text-xs font-bold bg-black text-white">Sou Passageiro</button>
            <button id="trips-role-drv" onclick="setTripsRole('driver')" class="px-4 py-1.5 rounded-full text-xs font-bold text-gray-600 flex items-center gap-1">Sou Motorista <span id="badge-trips-drv-pending" class="hidden px-1.5 rounded-full bg-amber-400 text-black text-[10px] font-extrabold">0</span></button>
          </div>
        </div>
        <div class="bg-white rounded-2xl border overflow-hidden shadow-sm">
          <div class="px-4 py-2 bg-gray-50 border-b text-xs font-bold flex justify-between items-center">
            <span id="trips-map-label">🗺️ Acompanhamento ao Vivo (Google Maps)</span>
            <a id="trips-gmaps-ext" href="#" target="_blank" rel="noopener" class="text-[#1A73E8] text-[10px]">Navegar no Google Maps ↗</a>
          </div>
          <div class="h-52 sm:h-60 map-shell"><iframe id="gmaps-embed-trips" class="map-layer-full" loading="eager" referrerpolicy="no-referrer-when-downgrade" allowfullscreen="" title="Google Maps Viagem Ativa"></iframe></div>
        </div>
        <div id="trips-pax-view" class="space-y-4"></div>
        <div id="trips-drv-view" class="hidden space-y-4"></div>
      </div>
    </section>

    <!-- ABA 6: CHAT -->
    <section id="tab-chat" class="tab-panel hidden fade-in p-3 sm:p-5">
      <div class="max-w-6xl mx-auto bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden grid grid-cols-1 md:grid-cols-12 min-h-[calc(100vh-140px)] max-h-[760px]">
        <div class="md:col-span-4 border-b md:border-b-0 md:border-r border-gray-200 flex flex-col">
          <div class="p-4 border-b"><h2 class="font-extrabold text-lg">Conversas</h2></div>
          <div id="chat-threads-list" class="flex-1 overflow-y-auto divide-y"></div>
        </div>
        <div class="md:col-span-8 flex flex-col min-h-[420px]">
          <div class="px-4 py-3 bg-gray-50 border-b flex flex-wrap items-center justify-between gap-2">
            <div id="chat-active-name" class="font-extrabold text-sm">Conversa</div>
            <div class="flex flex-wrap gap-1.5">
              <button onclick="sendMyPixInChat()" class="px-2.5 py-1.5 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200 text-[11px] font-bold">⚡ Enviar Pix</button>
              <button onclick="openNegotiateDrawer()" class="px-2.5 py-1.5 rounded-xl bg-amber-50 text-amber-800 border border-amber-200 text-[11px] font-bold">🤝 Negociar</button>
              <button onclick="openGPSDrawer()" class="px-2.5 py-1.5 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-[11px] font-bold">📍 Enviar GPS</button>
            </div>
          </div>
          <div id="chat-active-messages" class="flex-1 overflow-y-auto p-4 space-y-3 bg-gray-100"></div>
          <div id="chat-gps-drawer" class="hidden px-4 py-3 bg-blue-50 border-t flex flex-wrap gap-2 text-xs">
            <button type="button" onclick="sendChatGPSPreset('Ponta Negra, Natal', -5.8825, -35.1744)" class="px-3 py-1.5 rounded-lg bg-white border font-bold">📍 Ponta Negra • Natal</button>
            <button type="button" onclick="sendChatGPSPreset('Praça do Coreto, Acari', -6.4356, -36.6386)" class="px-3 py-1.5 rounded-lg bg-white border font-bold">📍 Coreto • Acari</button>
            <button type="button" onclick="sendChatGPSPreset('Rodoviária de Caicó', -6.4581, -37.0978)" class="px-3 py-1.5 rounded-lg bg-white border font-bold">📍 Rodoviária • Caicó</button>
          </div>
          <div id="chat-neg-drawer" class="hidden px-4 py-3 bg-amber-50 border-t grid grid-cols-1 sm:grid-cols-3 gap-2">
            <select id="neg-subject" class="px-2 py-1.5 rounded-lg bg-white border text-xs font-semibold"><option>Valor da carona</option><option>Taxa porta a porta</option><option>Ajuste de horário</option></select>
            <input id="neg-amount" type="number" min="1" value="15" class="px-2 py-1.5 rounded-lg bg-white border text-xs font-bold text-center">
            <button type="button" onclick="sendChatProposal()" class="bg-black text-white rounded-lg text-xs font-bold py-1.5">Enviar proposta</button>
          </div>
          <form onsubmit="sendActiveChatMsg(event)" class="p-3 bg-white border-t flex gap-2">
            <input id="chat-active-input" type="text" placeholder="Escreva sua mensagem..." class="flex-1 px-3 py-2.5 rounded-xl bg-gray-100 text-sm outline-none">
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-black text-white text-xs font-bold">Enviar</button>
          </form>
        </div>
      </div>
    </section>

    <!-- ABA 7: HISTÓRICO AUTOMÁTICO -->
    <section id="tab-historico" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-6xl mx-auto space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div><span class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-black text-white text-[10px] font-bold uppercase mb-1">Registro Automático</span><h2 class="font-extrabold text-2xl">Histórico de Percursos</h2></div>
          <div class="flex flex-wrap gap-2">
            <button onclick="exportHistoryCSV()" class="px-3.5 py-2 rounded-xl bg-white border text-xs font-bold">⬇ Exportar CSV</button>
            <button onclick="exportHistoryJSON()" class="px-3.5 py-2 rounded-xl bg-black text-white text-xs font-bold">⬇ Exportar JSON</button>
          </div>
        </div>
        <div id="hist-kpis" class="grid grid-cols-2 lg:grid-cols-4 gap-3"></div>
        <div class="bg-white rounded-2xl p-4 border grid grid-cols-1 md:grid-cols-12 gap-2">
          <input id="hist-search" type="text" oninput="renderHistory()" placeholder="Buscar por cidade, código PER- ou motorista..." class="md:col-span-6 px-3.5 py-2 rounded-xl bg-gray-100 text-xs">
          <select id="hist-type-filter" onchange="renderHistory()" class="md:col-span-3 px-3 py-2 rounded-xl bg-gray-100 text-xs font-bold"><option value="all">Todos os tipos</option><option value="Publicada">Publicadas</option><option value="Reserva">Reservas</option><option value="Leilão">Leilão</option><option value="Encomenda">Encomendas</option></select>
          <select id="hist-status-filter" onchange="renderHistory()" class="md:col-span-3 px-3 py-2 rounded-xl bg-gray-100 text-xs font-bold"><option value="all">Todos status</option><option value="ativas">Ativas</option><option value="concluidas">Concluídas</option><option value="canceladas">Canceladas</option></select>
        </div>
        <div id="hist-list" class="space-y-3"></div>
      </div>
    </section>

    <!-- ABA 8: PAGAMENTOS PIX -->
    <section id="tab-pagamentos" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-5xl mx-auto space-y-5">
        <h2 class="font-extrabold text-2xl">Pagamentos Pix &amp; Comprovantes</h2>
        <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4 text-xs text-emerald-950">🔒 <b>Zero cartões solicitados ou armazenados:</b> todos os pagamentos do RotaCar são realizados via Pix direto ao motorista ou em dinheiro no embarque.</div>
        <div id="payments-summary-grid" class="grid grid-cols-1 sm:grid-cols-3 gap-4"></div>
        <div class="bg-white rounded-2xl border overflow-hidden">
          <div class="px-4 py-3 border-b flex flex-wrap justify-between items-center gap-2">
            <span class="font-bold text-sm">Transações</span>
            <div class="flex gap-1 text-[10px] font-bold">
              <button onclick="payFilter='all';renderPayments()" class="px-2.5 py-1 rounded-full bg-black text-white">Todos</button>
              <button onclick="payFilter='confirmado';renderPayments()" class="px-2.5 py-1 rounded-full border">Confirmados</button>
              <button onclick="payFilter='analise';renderPayments()" class="px-2.5 py-1 rounded-full border">Em análise</button>
              <button onclick="payFilter='estornado';renderPayments()" class="px-2.5 py-1 rounded-full border">Estornados</button>
            </div>
          </div>
          <div class="overflow-x-auto"><table class="w-full text-left text-xs"><thead class="bg-gray-100 uppercase text-[10px]"><tr><th class="px-4 py-2">Rota</th><th class="px-4 py-2">Status</th><th class="px-4 py-2 text-right">Valor</th><th class="px-4 py-2 text-right">Recibo</th></tr></thead><tbody id="payments-txns-body" class="divide-y"></tbody></table></div>
        </div>
      </div>
    </section>

    <!-- ABA 9: MOTORISTA (WIZARD 5 ETAPAS) -->
    <section id="tab-motorista" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-5xl mx-auto space-y-5">
        <div class="flex flex-wrap justify-between items-center gap-3">
          <div><h2 class="font-extrabold text-2xl">Central do Motorista &amp; Pix</h2><p class="text-xs text-gray-600">Cadastro completo em 5 etapas com fotos obrigatórias e chave/QR Code Pix.</p></div>
          <button onclick="openDriverWizard(1)" class="px-4 py-2.5 rounded-xl bg-black text-white text-xs font-bold">Cadastro 5 Etapas</button>
        </div>
        <div id="driver-overview" class="space-y-4"></div>
        <div id="driver-wizard-wrap" class="hidden bg-white rounded-3xl p-5 border space-y-4">
          <div class="flex justify-between items-center border-b pb-3"><h3 class="font-extrabold text-lg">Cadastro 5 Etapas</h3><button onclick="closeDriverWizard()" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div>
          <div id="wiz-stepper" class="grid grid-cols-2 sm:grid-cols-5 gap-2"></div>
          <div id="wiz-content"></div>
          <div class="flex justify-between pt-3 border-t">
            <button type="button" onclick="wizardStep(-1)" class="px-4 py-2 rounded-xl bg-gray-100 text-xs font-bold">← Voltar</button>
            <div class="flex gap-2">
              <button type="button" onclick="fillWizardDemo()" class="px-3 py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-xs font-bold">Preencher exemplo</button>
              <button type="button" id="wiz-next-btn" onclick="wizardStep(1)" class="px-5 py-2 rounded-xl bg-black text-white text-xs font-bold">Próxima →</button>
              <button type="button" id="wiz-submit-btn" onclick="submitDriverWizard()" class="hidden px-5 py-2 rounded-xl bg-emerald-500 text-white text-xs font-bold">Salvar ✓</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ABA 10: SEGURANÇA v2.1 -->
    <section id="tab-seguranca" class="tab-panel hidden fade-in p-3 sm:p-6">
      <div class="max-w-5xl mx-auto space-y-5">
        <div class="bg-black text-white rounded-3xl p-6 flex flex-wrap justify-between items-center gap-4">
          <div><div class="text-[10px] font-bold uppercase text-emerald-400">🛡️ Política de Segurança RotaCar v2.1</div><h2 class="font-extrabold text-2xl mt-1">Sua segurança em cada trecho</h2></div>
          <div class="flex gap-2"><button onclick="openSOSModal()" class="px-5 py-3 rounded-xl bg-red-500 text-white text-xs font-extrabold">🚨 SOS</button><button onclick="printSafetyPolicy()" class="px-4 py-2 rounded-xl bg-white/15 text-xs font-bold">Imprimir / PDF</button></div>
        </div>
        <div class="bg-white rounded-2xl p-4 border flex flex-wrap justify-between items-center gap-2 text-xs">
          <label class="flex items-center gap-2 font-semibold"><input id="sec-policy-accept" type="checkbox" onchange="togglePolicyAccept(this.checked)" class="accent-black">Li e aceito a Política de Segurança v2.1</label>
          <div class="flex items-center gap-2"><span id="sec-policy-status"></span><button onclick="resetDemo()" class="px-3 py-1 rounded-lg bg-gray-100 font-bold">Restaurar demo</button></div>
        </div>
        <input id="sec-search" type="text" oninput="renderSecurityTab()" placeholder="Pesquisar na Política de Segurança..." class="w-full px-4 py-2.5 rounded-xl bg-white border text-xs outline-none">
        <div id="sec-sections-list" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-white rounded-2xl p-4 border space-y-2"><h3 class="font-extrabold text-sm">Contatos de Confiança</h3><form onsubmit="addTrustedContact(event)" class="grid grid-cols-3 gap-1.5"><input id="tc-name" required="" placeholder="Nome" class="px-2 py-1.5 rounded bg-gray-100 text-xs"><input id="tc-rel" required="" placeholder="Relação" class="px-2 py-1.5 rounded bg-gray-100 text-xs"><input id="tc-phone" required="" placeholder="WhatsApp" class="px-2 py-1.5 rounded bg-gray-100 text-xs"><button class="col-span-3 py-2 rounded-xl bg-black text-white text-xs font-bold">+ Adicionar</button></form><div id="sec-contacts-list" class="space-y-1.5"></div></div>
          <div class="bg-white rounded-2xl p-4 border space-y-2"><h3 class="font-extrabold text-sm">Reportar Incidente</h3><form onsubmit="submitIncidentReport(event)" class="space-y-2"><select id="rep-type" class="w-full p-2 rounded bg-gray-100 text-xs"><option>Estorno Pix não realizado</option><option>Direção imprudente</option><option>Comportamento inadequado</option></select><textarea id="rep-desc" required="" rows="2" class="w-full p-2 rounded bg-gray-100 text-xs" placeholder="Descreva o ocorrido..."></textarea><button class="w-full py-2 rounded-xl bg-red-500 text-white text-xs font-bold">Gerar Protocolo SEG</button></form><div id="sec-reports-list" class="space-y-1"></div></div>
        </div>
      </div>
    </section>
  </main>

  <!-- RODAPÉ -->
  <footer class="bg-white border-t border-gray-200 mt-auto py-4 px-4 sm:px-6 no-print">
    <div class="max-w-[1440px] mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
      <div class="flex items-center gap-2 cursor-pointer" onclick="switchTab('buscar')">
        <svg width="26" height="26" viewBox="108 66 296 378" xmlns="http://www.w3.org/2000/svg"><path d="M 156 396 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 222 268" fill="none" stroke="#000000" stroke-width="46" stroke-linejoin="round"></path><path d="M 156 370 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 244 268" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-dasharray="14 14"></path><path d="M 222 268 C 222 338, 282 396, 356 396" fill="none" stroke="#10B981" stroke-width="46"></path><path d="M 226 290 C 234 344, 286 392, 332 396" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-dasharray="14 14"></path><circle cx="156" cy="396" r="34" fill="#000000"></circle><circle cx="222" cy="268" r="30" fill="#000000"></circle><circle cx="356" cy="396" r="34" fill="#10B981"></circle></svg>
        <span class="font-extrabold text-sm"><span class="text-black">Rota</span><span class="text-emerald-500">Car</span></span>
        <span class="text-xs text-gray-500">· RN &amp; Nordeste</span>
      </div>
      <div class="flex flex-wrap gap-2 text-xs font-bold">
        <button onclick="openGMapsConfigModal()" class="px-3 py-1 rounded-full bg-blue-50 text-[#1A73E8] border border-blue-200">Google Maps API</button>
        <button onclick="switchTab('seguranca')" class="px-3 py-1 rounded-full bg-gray-100">Segurança</button>
        <button onclick="openBrandModal()" class="px-3 py-1 rounded-full bg-black text-white">Baixar Kit GitHub / SVG</button>
      </div>
    </div>
  </footer>

  <!-- BOTÃO FLUTUANTE SOS (z-50) -->
  <button onclick="openSOSModal()" class="btn-tap fixed right-4 bottom-20 lg:bottom-6 p-3 rounded-full text-white shadow-2xl border-4 border-white flex flex-col items-center leading-none bg-red-500 no-print" style="z-index:50;">
    <span class="text-sm">🛡️</span><span class="text-[9px] font-extrabold">SOS</span>
  </button>

  <!-- BARRA INFERIOR MOBILE (z-40) -->
  <nav class="lg:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 grid grid-cols-5 h-16 no-print" style="z-index:40;">
    <button data-tab="buscar" onclick="switchTab('buscar')" class="mnav-btn flex flex-col items-center justify-center text-[10px] font-semibold">🗺️<span>Mapa</span></button>
    <button data-tab="leilao" onclick="switchTab('leilao')" class="mnav-btn flex flex-col items-center justify-center text-[10px] font-semibold">⚡<span>Leilão</span></button>
    <button data-tab="publicar" onclick="switchTab('publicar')" class="mnav-btn flex flex-col items-center justify-center text-[10px] font-semibold">➕<span>Publicar</span></button>
    <button data-tab="viagens" onclick="switchTab('viagens')" class="mnav-btn flex flex-col items-center justify-center text-[10px] font-semibold">🎫<span>Viagens</span></button>
    <button onclick="document.getElementById('mobile-more-modal').classList.remove('hidden')" class="flex flex-col items-center justify-center text-[10px] font-semibold text-gray-500">☰<span>Mais</span></button>
  </nav>

  <datalist id="cities-list"></datalist>
  <datalist id="landmarks-list"></datalist>
  <datalist id="cities-landmarks-list"></datalist>
  <div id="print-area" class="hidden"></div>

  <!-- MODAIS (z-100+) -->
  <div id="mobile-more-modal" class="hidden fixed inset-0 bg-black/50 flex items-end justify-center no-print" style="z-index:100;" onclick="this.classList.add('hidden')">
    <div class="bg-white w-full rounded-t-3xl p-5 grid grid-cols-2 gap-2 text-xs font-bold fade-in" onclick="event.stopPropagation()">
      <button onclick="closeModal('mobile-more-modal'); switchTab('encomendas')" class="p-3 rounded-xl bg-gray-100 text-left">📦 Encomendas</button>
      <button onclick="closeModal('mobile-more-modal'); switchTab('chat')" class="p-3 rounded-xl bg-gray-100 text-left">💬 Chat GPS</button>
      <button onclick="closeModal('mobile-more-modal'); switchTab('historico')" class="p-3 rounded-xl bg-gray-100 text-left">🕒 Histórico</button>
      <button onclick="closeModal('mobile-more-modal'); switchTab('motorista')" class="p-3 rounded-xl bg-gray-100 text-left">🚗 Motorista &amp; Pix</button>
      <button onclick="closeModal('mobile-more-modal'); switchTab('pagamentos')" class="p-3 rounded-xl bg-gray-100 text-left">🧾 Pagamentos</button>
      <button onclick="closeModal('mobile-more-modal'); switchTab('seguranca')" class="p-3 rounded-xl bg-gray-100 text-left">🛡️ Segurança</button>
      <button onclick="closeModal('mobile-more-modal'); openGMapsConfigModal()" class="p-3 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-left">🔑 Google Maps API</button>
      <button onclick="closeModal('mobile-more-modal'); openBrandModal()" class="p-3 rounded-xl bg-emerald-50 text-emerald-800 border border-emerald-200 text-left">🎨 Kit GitHub</button>
    </div>
  </div>

  <!-- MODAL CONFIGURAR GOOGLE MAPS API -->
  <div id="gmaps-config-modal" class="hidden fixed inset-0 bg-black/60 flex items-center justify-center p-4 no-print" style="z-index:110;" onclick="closeModal('gmaps-config-modal')">
    <div class="bg-white w-full max-w-lg rounded-3xl p-5 shadow-2xl space-y-4 max-h-[90vh] overflow-y-auto" onclick="event.stopPropagation()">
      <div class="flex justify-between items-center border-b pb-3">
        <div>
          <h3 class="font-extrabold text-lg">Configurar Google Maps API</h3>
          <p class="text-[11px] text-gray-500">Sem chave, o Google Maps já abre automaticamente via Embed.</p>
        </div>
        <button onclick="closeModal('gmaps-config-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button>
      </div>
      <div id="gmaps-status-banner" class="rounded-xl p-3 text-xs font-semibold border"></div>
      <div class="space-y-2">
        <label class="text-[11px] font-bold text-gray-700">Chave de API (AIza...)</label>
        <input id="gmaps-key-input" type="text" placeholder="AIzaSy..." class="w-full px-3 py-2.5 rounded-xl bg-gray-100 focus:bg-white border font-mono text-xs outline-none">
        <div class="grid grid-cols-3 gap-2 text-xs font-bold">
          <button type="button" onclick="saveGMapsKey()" class="py-2.5 rounded-xl bg-[#1A73E8] text-white">Salvar e Ativar</button>
          <button type="button" onclick="testGMapsKey()" class="py-2.5 rounded-xl bg-gray-100 border">Testar Chave</button>
          <button type="button" onclick="clearGMapsKey()" class="py-2.5 rounded-xl bg-red-50 text-red-600 border border-red-200">Limpar</button>
        </div>
      </div>
      <div class="rounded-2xl bg-gray-50 border p-3 text-[11px] text-gray-700 space-y-1">
        <div class="font-extrabold text-black">Guia rápido para GitHub Pages:</div>
        <ol class="list-decimal list-inside space-y-0.5">
          <li>Ative: <b>Maps JavaScript API</b>, <b>Directions API</b> e <b>Places API</b>.</li>
          <li>Restrinja por <b>HTTP referrer</b>: <code>https://SEU-USUARIO.github.io/*</code>.</li>
          <li>Cole acima ou em <code>DEFAULT_GOOGLE_MAPS_API_KEY</code> no topo do script.</li>
        </ol>
      </div>
    </div>
  </div>

  <!-- MODAL DETALHES HISTÓRICO -->
  <div id="hist-detail-modal" class="hidden fixed inset-0 bg-black/60 flex items-center justify-center p-4 no-print" style="z-index:110;" onclick="closeModal('hist-detail-modal')">
    <div class="bg-white w-full max-w-2xl rounded-3xl p-5 shadow-2xl space-y-3 max-h-[90vh] overflow-y-auto" onclick="event.stopPropagation()">
      <div class="flex justify-between items-center"><h3 id="hdm-title" class="font-extrabold text-base">Detalhes do Percurso</h3><button onclick="closeModal('hist-detail-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div>
      <div class="h-56 map-shell rounded-2xl border"><iframe id="gmaps-embed-hist" class="map-layer-full" loading="eager" referrerpolicy="no-referrer-when-downgrade" allowfullscreen="" title="Google Maps Histórico"></iframe></div>
      <div id="hdm-body" class="space-y-2 text-xs"></div>
    </div>
  </div>

  <div id="checkout-modal" class="hidden fixed inset-0 bg-black/55 flex items-end sm:items-center justify-center p-0 sm:p-4 no-print" style="z-index:110;"><div class="bg-white w-full max-w-2xl max-h-[94vh] rounded-t-3xl sm:rounded-3xl shadow-2xl flex flex-col overflow-hidden"><div class="px-5 py-4 border-b flex justify-between items-center"><div><h3 id="ck-title" class="font-extrabold text-lg">Checkout Pix</h3><p id="ck-sub" class="text-xs text-gray-500"></p></div><button onclick="closeModal('checkout-modal')" class="w-9 h-9 rounded-full bg-gray-100 font-bold">✕</button></div><div id="ck-body" class="p-5 overflow-y-auto space-y-4 flex-1"></div></div></div>
  <div id="vehicle-modal" class="hidden fixed inset-0 bg-black/65 flex items-end sm:items-center justify-center p-0 sm:p-4 no-print" style="z-index:110;" onclick="closeModal('vehicle-modal')"><div class="bg-white w-full max-w-lg rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl space-y-3" onclick="event.stopPropagation()"><div class="flex justify-between items-center"><h3 id="vm-title" class="font-extrabold text-lg">Veículo</h3><button onclick="closeModal('vehicle-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div><div id="vm-body" class="space-y-3"></div></div></div>
  <div id="user-profile-modal" class="hidden fixed inset-0 bg-black/55 flex items-center justify-center p-4 no-print" style="z-index:110;"><div class="bg-white w-full max-w-lg rounded-3xl p-5 shadow-2xl space-y-3"><div class="flex justify-between items-center"><h3 class="font-extrabold text-lg">Meu Cadastro</h3><button onclick="closeModal('user-profile-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div><div id="user-profile-body"></div></div></div>
  <div id="notifications-modal" class="hidden fixed inset-0 bg-black/55 flex items-center justify-center p-4 no-print" style="z-index:110;"><div class="bg-white w-full max-w-lg max-h-[85vh] rounded-3xl flex flex-col overflow-hidden"><div class="px-5 py-4 border-b flex justify-between items-center"><h3 class="font-extrabold text-lg">Central de Notificações</h3><button onclick="closeModal('notifications-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div><div id="notifications-body" class="p-4 overflow-y-auto space-y-2 bg-gray-50 flex-1"></div></div></div>
  <div id="refuse-modal" class="hidden fixed inset-0 bg-black/65 flex items-center justify-center p-4 no-print" style="z-index:110;"><div class="bg-white w-full max-w-md rounded-3xl p-5 space-y-3"><div class="flex justify-between items-center"><h3 class="font-extrabold text-base text-red-600">Recusar &amp; Estornar Pix</h3><button onclick="closeModal('refuse-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div><div id="refuse-body"></div></div></div>
  <div id="review-modal" class="hidden fixed inset-0 bg-black/60 flex items-center justify-center p-4 no-print" style="z-index:110;"><div class="bg-white w-full max-w-md rounded-3xl p-5 space-y-3"><div class="flex justify-between items-center"><h3 id="rev-title" class="font-extrabold">Avaliar Viagem</h3><button onclick="closeModal('review-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div><div id="rev-body" class="space-y-3"></div></div></div>
  <div id="sos-modal" class="hidden fixed inset-0 bg-black/75 flex items-center justify-center p-4 no-print" style="z-index:120;"><div class="bg-white w-full max-w-md rounded-3xl p-6 space-y-4"><div class="flex justify-between items-center"><h3 class="font-extrabold text-lg text-red-600">🚨 Emergência SOS</h3><button onclick="closeSOSModal()" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button></div><div class="bg-red-50 border border-red-200 rounded-2xl p-4 text-center"><div id="sos-timer" class="text-4xl font-extrabold text-red-600 font-mono">3</div><button onclick="cancelSOSCountdown()" class="mt-2 px-4 py-1 rounded-full bg-white border text-xs font-bold">Cancelar</button></div><div class="grid grid-cols-2 gap-2 text-xs font-bold"><a href="tel:190" class="p-3 rounded-xl bg-black text-white text-center" target="_blank" rel="noopener noreferrer">190 · PM</a><a href="tel:191" class="p-3 rounded-xl bg-black text-white text-center" target="_blank" rel="noopener noreferrer">191 · PRF</a><a href="tel:192" class="p-3 rounded-xl bg-red-500 text-white text-center" target="_blank" rel="noopener noreferrer">192 · SAMU</a><a href="tel:193" class="p-3 rounded-xl bg-red-500 text-white text-center" target="_blank" rel="noopener noreferrer">193 · Bombeiros</a></div><textarea id="sos-alert-text" readonly="" rows="2" class="w-full p-2 rounded-xl bg-gray-100 text-[11px] font-mono"></textarea></div></div>

  <!-- MODAL MARCA & KIT GITHUB (COM EXPORTAÇÃO CONFIÁVEL P/ MOBILE & SANDBOX) -->
  <div id="brand-modal" class="hidden fixed inset-0 bg-black/60 flex items-center justify-center p-3 sm:p-4 no-print" style="z-index:110;" onclick="closeModal('brand-modal')">
    <div class="bg-white w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-3xl p-4 sm:p-5 shadow-2xl space-y-4" onclick="event.stopPropagation()">
      <div class="flex justify-between items-center sticky top-0 bg-white pb-2 border-b border-gray-100 z-10">
        <h3 class="font-extrabold text-lg">Marca RotaCar &amp; Kit GitHub</h3>
        <button onclick="closeModal('brand-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold hover:bg-gray-200">✕</button>
      </div>
      <div id="brand-modal-body" class="space-y-4"></div>
    </div>
  </div>

  <!-- MODAL GENÉRICO DE EXPORTAÇÃO (USADO POR CSV/JSON DO HISTÓRICO NO MOBILE) -->
  <div id="export-viewer-modal" class="hidden fixed inset-0 bg-black/65 flex items-center justify-center p-3 sm:p-4 no-print" style="z-index:115;" onclick="closeModal('export-viewer-modal')">
    <div class="bg-white w-full max-w-2xl max-h-[90vh] overflow-y-auto rounded-3xl p-4 sm:p-5 shadow-2xl space-y-3" onclick="event.stopPropagation()">
      <div class="flex justify-between items-center border-b pb-2">
        <h3 id="evm-title" class="font-extrabold text-base">Exportar arquivo</h3>
        <button onclick="closeModal('export-viewer-modal')" class="w-8 h-8 rounded-full bg-gray-100 font-bold">✕</button>
      </div>
      <div id="evm-body" class="space-y-3"></div>
    </div>
  </div>

  <div id="toast-container" class="no-print"></div>

  <script>
    /*************************************************************************
     * 0. CAPTURA LIMPA DO HTML INICIAL + DETECÇÃO DE PREVIEW/WEBVIEW
     *************************************************************************/
    const INITIAL_HEAD_HTML = document.head.innerHTML;
    const INITIAL_BODY_HTML = document.body.innerHTML;
    const isEmbeddedPreview = (window.self !== window.top) || /wv\)|WebView/i.test(navigator.userAgent);
    const DEFAULT_GOOGLE_MAPS_API_KEY = '';
    const GMAPS_STORAGE_KEY = 'rotacar_gmaps_api_key';

    function buildCleanIndexHTML() {
      return `<!DOCTYPE html>\n<html lang="pt-BR">\n<head>\n${INITIAL_HEAD_HTML}\n</head>\n<body class="min-h-screen flex flex-col pb-20 lg:pb-0">\n${INITIAL_BODY_HTML}\n</body>\n</html>`;
    }

    /*************************************************************************
     * 1. LOGOMARCA OFICIAL, KIT GITHUB & MOTOR CONFIÁVEL DE EXPORTAÇÃO
     *************************************************************************/
    const LOGO_PATHS_LIGHT = `
      <path d="M 156 396 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 222 268" fill="none" stroke="#000000" stroke-width="46" stroke-linecap="butt" stroke-linejoin="round" />
      <path d="M 156 370 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 244 268" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-dasharray="14 14" stroke-linecap="round" />
      <path d="M 222 268 C 222 338, 282 396, 356 396" fill="none" stroke="#10B981" stroke-width="46" stroke-linecap="butt" />
      <path d="M 226 290 C 234 344, 286 392, 332 396" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-dasharray="14 14" stroke-linecap="round" />
      <circle cx="156" cy="396" r="34" fill="#000000" />
      <circle cx="222" cy="268" r="30" fill="#000000" />
      <circle cx="356" cy="396" r="34" fill="#10B981" />`;
    const LOGO_PATHS_DARK = `
      <path d="M 156 396 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 222 268" fill="none" stroke="#FFFFFF" stroke-width="46" stroke-linecap="butt" stroke-linejoin="round" />
      <path d="M 156 370 L 156 176 A 60 60 0 0 1 216 116 L 280 116 A 76 76 0 0 1 280 268 L 244 268" fill="none" stroke="#000000" stroke-width="5" stroke-dasharray="14 14" stroke-linecap="round" />
      <path d="M 222 268 C 222 338, 282 396, 356 396" fill="none" stroke="#10B981" stroke-width="46" stroke-linecap="butt" />
      <path d="M 226 290 C 234 344, 286 392, 332 396" fill="none" stroke="#000000" stroke-width="5" stroke-dasharray="14 14" stroke-linecap="round" />
      <circle cx="156" cy="396" r="34" fill="#FFFFFF" />
      <circle cx="222" cy="268" r="30" fill="#FFFFFF" />
      <circle cx="356" cy="396" r="34" fill="#10B981" />`;

    function getLogoLightVerticalSVG(s=512){return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="${s}" height="${s}"><rect width="512" height="512" fill="#FFFFFF"/><g transform="translate(87,16) scale(0.66)">${LOGO_PATHS_LIGHT}</g><text x="256" y="392" text-anchor="middle" font-family="Inter,sans-serif" font-size="78" font-weight="800"><tspan fill="#000">Rota</tspan><tspan fill="#10B981">Car</tspan></text></svg>`;}
    function getLogoDarkHorizontalSVG(){return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 96" width="360" height="96"><rect width="360" height="96" fill="#000"/><g transform="translate(0,2) scale(0.18)">${LOGO_PATHS_DARK}</g><text x="100" y="65" font-family="Inter,sans-serif" font-size="52" font-weight="800"><tspan fill="#FFF">Rota</tspan><tspan fill="#10B981">Car</tspan></text></svg>`;}
    function getIconLightSVG(s=512){return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="108 66 296 378" width="${s}" height="${s}"><rect x="108" y="66" width="296" height="378" rx="64" fill="#FFFFFF"/>${LOGO_PATHS_LIGHT}</svg>`;}
    function getPrintLogoHTML(){return `<div style="display:flex;align-items:center;gap:8px;margin-bottom:12px;padding-bottom:10px;border-bottom:1px solid #e5e7eb;"><svg width="32" height="32" viewBox="108 66 296 378" xmlns="http://www.w3.org/2000/svg">${LOGO_PATHS_LIGHT}</svg><span style="font-family:Inter,sans-serif;font-size:20px;font-weight:800;"><span style="color:#000">Rota</span><span style="color:#10B981">Car</span></span></div>`;}

    function buildManifestJSON(){
      return JSON.stringify({
        name: 'RotaCar — Caronas, Leilão & Encomendas',
        short_name: 'RotaCar',
        start_url: './index.html',
        display: 'standalone',
        background_color: '#FFFFFF',
        theme_color: '#FFFFFF',
        icons: [{ src: './assets/rotacar-icon.svg', sizes: 'any', type: 'image/svg+xml', purpose: 'any maskable' }]
      }, null, 2);
    }

    function buildReadmeMD(){
      return `# RotaCar — Caronas, Leilão, Encomendas & Segurança

Aplicativo web de caronas compartilhadas com **Google Maps automático**, motor real de **trechos parciais (\`segments[]\`)**, **leilão reverso**, **pagamento direto via Pix** (zero cartões) e **encomendas**.

## Estrutura de pastas sugerida
\`\`\`text
rotacar/
├── index.html
├── manifest.json
├── README.md
└── assets/
    ├── rotacar-logo-light.svg
    ├── rotacar-logo-dark.svg
    ├── rotacar-icon.svg
    └── favicon.svg
\`\`\`

## Google Maps API (opcional)
Sem chave, o **Google Maps real já abre automaticamente via Embed**. Para ativar a **Google Maps JavaScript API oficial** (DirectionsService, Places e camada de trânsito):
1. No Google Cloud, ative *Maps JavaScript API*, *Directions API* e *Places API*.
2. Restrinja a chave por *HTTP referrer*: \`https://SEU-USUARIO.github.io/*\`.
3. Cole a chave no botão **🔑 API** do app ou em \`DEFAULT_GOOGLE_MAPS_API_KEY\` dentro do \`index.html\`.

## Publicar no GitHub Pages
1. Suba os arquivos acima na branch \`main\`.
2. Vá em **Settings → Pages → Deploy from a branch (\`main\`, \`/root\`)**.`;
    }

    const EXPORT_FILES = [
      { key: 'index', filename: 'index.html', mime: 'text/html;charset=utf-8', label: 'index.html completo', desc: 'Aplicativo inteiro pronto para GitHub Pages', primary: true, gen: () => buildCleanIndexHTML() },
      { key: 'logo-light', filename: 'rotacar-logo-light.svg', mime: 'image/svg+xml', label: 'rotacar-logo-light.svg', desc: 'assets/', gen: () => getLogoLightVerticalSVG(512) },
      { key: 'logo-dark', filename: 'rotacar-logo-dark.svg', mime: 'image/svg+xml', label: 'rotacar-logo-dark.svg', desc: 'assets/', gen: () => getLogoDarkHorizontalSVG() },
      { key: 'icon', filename: 'rotacar-icon.svg', mime: 'image/svg+xml', label: 'rotacar-icon.svg', desc: 'assets/', gen: () => getIconLightSVG(512) },
      { key: 'favicon', filename: 'favicon.svg', mime: 'image/svg+xml', label: 'favicon.svg', desc: 'assets/', gen: () => getIconLightSVG(512) },
      { key: 'manifest', filename: 'manifest.json', mime: 'application/json', label: 'manifest.json', desc: 'raiz', gen: () => buildManifestJSON() },
      { key: 'readme', filename: 'README.md', mime: 'text/markdown;charset=utf-8', label: 'README.md', desc: 'raiz', gen: () => buildReadmeMD() }
    ];

    let activeViewerData = null;

    function getExportItem(key){ return EXPORT_FILES.find(f => f.key === key); }
    function formatKB(str){ return (new Blob([str]).size / 1024).toFixed(1) + ' KB'; }

    // Cópia robusta com Clipboard API + fallback obrigatório textarea/execCommand
    async function copyTextRobust(text, btnEl=null){
      let ok = false;
      if (navigator.clipboard && window.isSecureContext) {
        try { await navigator.clipboard.writeText(text); ok = true; } catch(e){ ok = false; }
      }
      if (!ok) {
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.left = '-9999px';
          ta.style.top = '0';
          document.body.appendChild(ta);
          ta.focus();
          ta.select();
          ta.setSelectionRange(0, text.length);
          ok = document.execCommand('copy');
          document.body.removeChild(ta);
        } catch(e){ ok = false; }
      }
      if (ok) {
        if (btnEl) {
          const old = btnEl.innerHTML;
          btnEl.innerHTML = '✓ Copiado!';
          setTimeout(() => { btnEl.innerHTML = old; }, 2000);
        }
        showToast('Copiado! Cole no GitHub (Create new file).', 'success');
      } else {
        showToast('Toque em "Ver" e selecione manualmente para copiar.', 'info');
      }
      return ok;
    }

    async function shareContentRobust(filename, content, mime){
      if (!navigator.share) { showToast('Compartilhamento não suportado neste navegador. Use Copiar.', 'info'); return; }
      try {
        const file = new File([content], filename, { type: mime });
        if (navigator.canShare && navigator.canShare({ files: [file] })) {
          await navigator.share({ title: filename, files: [file] });
          return;
        }
      } catch(e) { if (e?.name === 'AbortError') return; }
      try {
        await navigator.share({ title: filename, text: content.length > 90000 ? content.slice(0, 90000) : content });
      } catch(e) { if (e?.name !== 'AbortError') showToast('Use o botão Copiar código para salvar o arquivo.', 'info'); }
    }

    function triggerDownloadRobust(filename, content, mime, onFallbackOpenViewer){
      try {
        const blob = new Blob([content], { type: mime });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1500);
      } catch(e) {
        try {
          const a = document.createElement('a');
          a.href = `data:${mime},${encodeURIComponent(content)}`;
          a.download = filename;
          document.body.appendChild(a);
          a.click();
          a.remove();
        } catch(err){}
      }
      if (isEmbeddedPreview) {
        if (typeof onFallbackOpenViewer === 'function') onFallbackOpenViewer();
        showToast(`Se o download não iniciar aqui no preview, toque em "Copiar código" abaixo (${filename}).`, 'info');
      } else {
        showToast(`Download solicitado: ${filename}`, 'success');
      }
    }

    function openInlineBrandViewer(key){
      const item = getExportItem(key);
      if (!item) return;
      const content = item.gen();
      activeViewerData = { filename: item.filename, content, mime: item.mime };
      const box = document.getElementById('brand-code-viewer');
      if (!box) return;
      box.classList.remove('hidden');
      box.innerHTML = `
        <div class="rounded-2xl border border-slate-700 bg-[#0F172A] text-slate-100 p-3 space-y-2 fade-in">
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
            <div><b class="font-mono text-emerald-400">${item.filename}</b> <span class="text-slate-400 ml-1">${formatKB(content)}</span></div>
            <div class="flex flex-wrap gap-1.5 font-bold text-[11px]">
              <button type="button" onclick="selectViewerTextarea('brand-code-ta')" class="px-2.5 py-1 rounded-lg bg-slate-700 hover:bg-slate-600 text-white">Selecionar tudo</button>
              <button type="button" onclick="copyTextRobust(activeViewerData.content, this)" class="px-2.5 py-1 rounded-lg bg-emerald-500 hover:bg-emerald-600 text-white">Copiar tudo</button>
              <button type="button" onclick="document.getElementById('brand-code-viewer').classList.add('hidden')" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">Fechar</button>
            </div>
          </div>
          <textarea id="brand-code-ta" readonly class="w-full h-48 rounded-xl bg-slate-950 text-slate-100 font-mono text-[11px] p-3 border border-slate-800 outline-none resize-y"></textarea>
        </div>`;
      const ta = document.getElementById('brand-code-ta');
      if (ta) ta.value = content;
      box.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    function selectViewerTextarea(id){
      const ta = document.getElementById(id);
      if (!ta) return;
      ta.focus();
      ta.select();
      try { ta.setSelectionRange(0, ta.value.length); } catch(e){}
    }

    function copyExportItem(key, btn){ const it = getExportItem(key); if (it) copyTextRobust(it.gen(), btn); }
    function shareExportItem(key){ const it = getExportItem(key); if (it) shareContentRobust(it.filename, it.gen(), it.mime); }
    function downloadExportItem(key){ const it = getExportItem(key); if (it) triggerDownloadRobust(it.filename, it.gen(), it.mime, () => openInlineBrandViewer(key)); }

    // Viewer genérico (CSV / JSON do Histórico)
    function openGenericExportModal(filename, content, mime){
      activeViewerData = { filename, content, mime };
      document.getElementById('evm-title').textContent = `Exportar ${filename} (${formatKB(content)})`;
      document.getElementById('evm-body').innerHTML = `
        ${isEmbeddedPreview ? `<div class="rounded-xl p-2.5 bg-amber-50 border border-amber-200 text-[11px] text-amber-900">Neste preview mobile o navegador pode bloquear downloads diretos. Use <b>Copiar código</b> ou <b>Selecionar tudo</b> abaixo.</div>` : ''}
        <div class="flex flex-wrap gap-2 text-xs font-bold">
          <button type="button" onclick="copyTextRobust(activeViewerData.content, this)" class="flex-1 py-2 rounded-xl bg-emerald-500 text-white">Copiar código</button>
          <button type="button" onclick="selectViewerTextarea('evm-ta')" class="px-3 py-2 rounded-xl bg-gray-100 border">Selecionar tudo</button>
          ${navigator.share ? `<button type="button" onclick="shareContentRobust(activeViewerData.filename,activeViewerData.content,activeViewerData.mime)" class="px-3 py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200">Compartilhar</button>` : ''}
        </div>
        <textarea id="evm-ta" readonly class="w-full h-48 rounded-xl bg-[#0F172A] text-slate-100 font-mono text-[11px] p-3 outline-none"></textarea>`;
      document.getElementById('evm-ta').value = content;
      document.getElementById('export-viewer-modal').classList.remove('hidden');
    }

    function openBrandModal(){
      const canShare = !!navigator.share;
      const primary = EXPORT_FILES[0];
      const others = EXPORT_FILES.slice(1);
      document.getElementById('brand-modal-body').innerHTML = `
        ${isEmbeddedPreview ? `
          <div class="rounded-2xl p-3 bg-amber-50 border border-amber-200 text-xs text-amber-950 leading-relaxed">
            ⚠️ Neste preview mobile o navegador pode bloquear downloads diretos. Use <b>Copiar código</b> (ou <b>Ver</b>) para colar direto no GitHub.
          </div>` : ''}

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div class="rounded-2xl border bg-white p-3 flex justify-center">${getLogoLightVerticalSVG(136)}</div>
          <div class="rounded-2xl border bg-black p-3 flex items-center justify-center">${getLogoDarkHorizontalSVG().replace('width="360" height="96"','width="205" height="55"')}</div>
        </div>

        <!-- Card principal: index.html completo -->
        <div class="rounded-2xl bg-black text-white p-3.5 space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <div>
              <div class="font-extrabold text-sm">${primary.label}</div>
              <div class="text-[11px] text-gray-300">${primary.desc}</div>
            </div>
            <span class="text-[10px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-bold">Principal</span>
          </div>
          <div class="grid grid-cols-2 ${canShare ? 'sm:grid-cols-4' : 'sm:grid-cols-3'} gap-1.5 text-xs font-bold">
            <button type="button" onclick="copyExportItem('index', this)" class="py-2 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white">📋 Copiar código</button>
            <button type="button" onclick="openInlineBrandViewer('index')" class="py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white">👁 Ver</button>
            <button type="button" onclick="downloadExportItem('index')" class="py-2 rounded-xl bg-white text-black hover:bg-gray-100">⬇ Baixar</button>
            ${canShare ? `<button type="button" onclick="shareExportItem('index')" class="py-2 rounded-xl bg-[#1A73E8] text-white">↗ Compartilhar</button>` : ''}
          </div>
        </div>

        <!-- Grade dos outros 6 arquivos -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
          ${others.map(f => `
            <div class="rounded-2xl border border-gray-200 bg-gray-50 p-2.5 space-y-2">
              <div class="flex items-center justify-between gap-2 text-xs">
                <b class="font-mono truncate">${f.label}</b>
                <span class="text-[10px] text-gray-500 shrink-0">${f.desc}</span>
              </div>
              <div class="grid grid-cols-3 gap-1 text-[11px] font-bold">
                <button type="button" onclick="copyExportItem('${f.key}', this)" class="py-1.5 rounded-lg bg-emerald-500 text-white">Copiar</button>
                <button type="button" onclick="openInlineBrandViewer('${f.key}')" class="py-1.5 rounded-lg bg-white border border-gray-300">Ver</button>
                <button type="button" onclick="downloadExportItem('${f.key}')" class="py-1.5 rounded-lg bg-black text-white">Baixar</button>
              </div>
            </div>
          `).join('')}
        </div>

        <!-- Painel inline de visualização/cópia manual -->
        <div id="brand-code-viewer" class="hidden"></div>

        <!-- Dica retrátil GitHub pelo celular -->
        <details class="rounded-2xl border border-gray-200 bg-gray-50 text-xs overflow-hidden">
          <summary class="px-3.5 py-2.5 font-extrabold cursor-pointer">📱 Como subir no GitHub pelo celular (3 passos)</summary>
          <ol class="px-4 pb-3 pt-1 list-decimal list-inside space-y-1 text-gray-700 text-[11px]">
            <li>Toque em <b>Copiar código</b> no arquivo desejado.</li>
            <li>Abra seu repositório no <b>GitHub</b> → toque em <b>Add file &gt; Create new file</b>.</li>
            <li>Digite o nome (ex.: <code>index.html</code> ou <code>assets/favicon.svg</code>), cole e toque em <b>Commit changes</b>.</li>
          </ol>
        </details>`;
      document.getElementById('brand-modal').classList.remove('hidden');
    }

    /*************************************************************************
     * 2. BASE DE 35+ CIDADES/POLOS & UTILITÁRIOS
     *************************************************************************/
    const CITIES = {
      'Caicó': { lat: -6.4581, lng: -37.0978 }, 'Acari': { lat: -6.4356, lng: -36.6386 },
      'Currais Novos': { lat: -6.2611, lng: -36.5094 }, 'Natal': { lat: -5.7945, lng: -35.2110 },
      'Ponta Negra': { lat: -5.8825, lng: -35.1744 }, 'Parnamirim': { lat: -5.9156, lng: -35.2628 },
      'Macaíba': { lat: -5.8583, lng: -35.3539 }, 'São Gonçalo do Amarante': { lat: -5.7928, lng: -35.3292 },
      'Ceará-Mirim': { lat: -5.6339, lng: -35.4258 }, 'Santa Cruz': { lat: -6.2289, lng: -36.0231 },
      'Tangará': { lat: -6.1997, lng: -35.8022 }, 'Jucurutu': { lat: -6.0339, lng: -37.0200 },
      'Parelhas': { lat: -6.6900, lng: -36.6578 }, 'Cruzeta': { lat: -6.4125, lng: -36.7908 },
      'Jardim do Seridó': { lat: -6.5839, lng: -36.7742 }, 'Lagoa Nova': { lat: -6.1008, lng: -36.4828 },
      'Cerro Corá': { lat: -6.0461, lng: -36.3458 }, 'Florânia': { lat: -6.1269, lng: -36.8178 },
      'Carnaúba dos Dantas': { lat: -6.5553, lng: -36.5944 }, 'São José do Seridó': { lat: -6.4472, lng: -36.8781 },
      'Ouro Branco': { lat: -6.6997, lng: -36.9447 }, 'Equador': { lat: -6.9461, lng: -36.7186 },
      'Serra Negra do Norte': { lat: -6.6661, lng: -37.3983 }, 'São João do Sabugi': { lat: -6.7181, lng: -37.2028 },
      'Assú': { lat: -5.5767, lng: -36.9083 }, 'Mossoró': { lat: -5.1875, lng: -37.3442 },
      'Macau': { lat: -5.1144, lng: -36.6344 }, 'Pau dos Ferros': { lat: -6.1111, lng: -38.2061 },
      'Nova Cruz': { lat: -6.4783, lng: -35.4342 }, 'Apodi': { lat: -5.6642, lng: -37.7989 },
      'Patos': { lat: -7.0244, lng: -37.2800 }, 'Campina Grande': { lat: -7.2306, lng: -35.8811 },
      'João Pessoa': { lat: -7.1195, lng: -34.8450 }, 'Sousa': { lat: -6.7594, lng: -38.2317 },
      'Cajazeiras': { lat: -6.8894, lng: -38.5611 }, 'Recife': { lat: -8.0476, lng: -34.8770 },
      'Fortaleza': { lat: -3.7319, lng: -38.5267 }
    };
    const CITY_NAMES = Object.keys(CITIES);
    const LANDMARKS = ['Rodoviária de Caicó', 'UFRN CERES - Caicó', 'Praça do Coreto - Acari', 'Rodoviária de Currais Novos', 'Natal Shopping', 'Rodoviária de Natal', 'Ponta Negra - Praia', 'Aeroporto de Natal', 'Rodoviária de Mossoró'];
    const POLICY_SECTIONS = [
      { title: '1. Verificação de Motorista e Veículo', body: 'Exigência de CNH, marca, modelo, ano, placa Mercosul e fotos obrigatórias (frente, lateral e interior).' },
      { title: '2. Pix Direto & Estorno Imediato', body: 'Pagamento direto via Pix para a chave do motorista. Em caso de recusa, o estorno integral com ID E2E é obrigatório.' },
      { title: '3. Zero Cartões Armazenados', body: 'O RotaCar não solicita, não processa e não armazena dados de cartões de crédito ou débito.' },
      { title: '4. Google Maps Automático & GPS', body: 'Rotas exibidas automaticamente no Google Maps, envio de coordenadas no chat e links diretos de navegação.' },
      { title: '5. Código PIN no Embarque e Entrega', body: 'Passageiros e encomendas contam com código PIN exclusivo para confirmar embarque/entrega.' },
      { title: '6. Avaliação Mútua Inteligente', body: 'A cada viagem concluída, a nota bayesiana e o resumo descritivo são atualizados automaticamente.' },
      { title: '7. Histórico e Auditoria Automática', body: 'Todo percurso publicado, reserva, leilão ou encomenda é registrado no Histórico imutável.' },
      { title: '8. Canal SOS e Contatos de Confiança', body: 'Botão de emergência com contagem de 3s e acesso rápido a 190, 191, 192, 193 e WhatsApp de confiança.' }
    ];

    function stripAccents(s){return String(s||'').normalize('NFD').replace(/[\u0300-\u036f]/g,'');}
    function normTxt(s){return stripAccents(s).toLowerCase().trim();}
    function fmtBRL(v){return 'R$ '+Number(v||0).toFixed(2).replace('.',',');}
    function toDateStr(dt){return `${dt.getFullYear()}-${String(dt.getMonth()+1).padStart(2,'0')}-${String(dt.getDate()).padStart(2,'0')}`;}
    function toTimeStr(dt){return `${String(dt.getHours()).padStart(2,'0')}:${String(dt.getMinutes()).padStart(2,'0')}`;}
    function todayStr(){return toDateStr(new Date());}
    function parseDT(date,time){if(!date||!time)return null;const d=new Date(`${date}T${time}:00`);return isNaN(d.getTime())?null:d;}
    function fmtDurationMin(mins){const m=Math.max(0,Math.round(mins||0)),h=Math.floor(m/60),r=m%60;return h>0?`${h}h ${String(r).padStart(2,'0')}m`:`${r} min`;}
    function roundNext15Min(date){const d=new Date(date.getTime());d.setSeconds(0,0);const r=15-(d.getMinutes()%15);d.setMinutes(d.getMinutes()+(r===15?0:r));return d;}
    function fmtTimeDelta(diffMs){const a=Math.round(Math.abs(diffMs)/60000);if(a<=5)return 'Horário exato';const s=diffMs>=0?'+':'-',h=Math.floor(a/60),m=a%60;return h===0?`${s}${m} min`:`${s}${h}h${m>0?String(m).padStart(2,'0'):''}`;}
    function resolveCoord(label){const n=normTxt(label);if(!n)return null;for(const [name,pt] of Object.entries(CITIES))if(normTxt(name)===n)return{...pt,matched:name};for(const [name,pt] of Object.entries(CITIES))if(n.includes(normTxt(name))||normTxt(name).includes(n))return{...pt,matched:name};return null;}
    function haversineKm(a,b,sin=1.24){if(!a||!b)return 0;const R=6371,dLat=(b.lat-a.lat)*Math.PI/180,dLon=(b.lng-a.lng)*Math.PI/180,x=Math.sin(dLat/2)**2+Math.cos(a.lat*Math.PI/180)*Math.cos(b.lat*Math.PI/180)*Math.sin(dLon/2)**2;return Math.max(1,Math.round(R*2*Math.atan2(Math.sqrt(x),Math.sqrt(1-x))*sin));}
    function estimateLegMinutes(km){return km<20?Math.round((km/42)*60+4):(km<=120?Math.round((km/72)*60+5):Math.round((km/82)*60+10));}

    function gmapsDirURL(origin, dest, waypoints=[]){
      const o=typeof origin==='string'?resolveCoord(origin):origin;
      const d=typeof dest==='string'?resolveCoord(dest):dest;
      const oStr=o?`${o.lat},${o.lng}`:String(origin||'Caicó, RN');
      const dStr=d?`${d.lat},${d.lng}`:String(dest||'Currais Novos, RN');
      let url=`https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(oStr)}&destination=${encodeURIComponent(dStr)}&travelmode=driving`;
      if(waypoints.length){
        const wp=waypoints.map(w=>{const c=typeof w==='string'?resolveCoord(w):w;return c?`${c.lat},${c.lng}`:w;}).join('|');
        url+=`&waypoints=${encodeURIComponent(wp)}`;
      }
      return url;
    }
    function gmapsSearchURL(lat,lng){return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(`${lat},${lng}`)}`;}
    function gmapsEmbedRouteURL(originLabel, destLabel, t='m'){
      const o = originLabel ? `${originLabel}, RN, Brasil` : 'Caicó, RN, Brasil';
      if (destLabel) return `https://maps.google.com/maps?saddr=${encodeURIComponent(o)}&daddr=${encodeURIComponent(`${destLabel}, RN, Brasil`)}&hl=pt-BR&t=${t}&output=embed`;
      return `https://maps.google.com/maps?q=${encodeURIComponent(o)}&hl=pt-BR&t=${t}&z=10&output=embed`;
    }
    function setIframeSrcSafe(iframeId, newSrc, loadingId=null){
      const el=document.getElementById(iframeId);
      if(!el || !newSrc || el.dataset.lastSrc === newSrc) return;
      el.dataset.lastSrc = newSrc;
      const loader=loadingId?document.getElementById(loadingId):null;
      if(loader){loader.classList.remove('hidden');el.onload=()=>loader.classList.add('hidden');}
      el.src = newSrc;
    }

    function generateQRSVG(seed,size=130){let h=2166136261;for(let i=0;i<seed.length;i++){h^=seed.charCodeAt(i);h=Math.imul(h,16777619);}const c=21,s=size/c;let r='';for(let y=0;y<c;y++)for(let x=0;x<c;x++){const f=(y<6&&x<6)||(y<6&&x>=c-6)||(y>=c-6&&x<6);let on=false;if(f){const ly=y<6?y:y-(c-6),lx=x<6?x:x-(c-6);on=ly===0||ly===5||lx===0||lx===5||(ly>=2&&ly<=3&&lx>=2&&lx<=3);}else{h=Math.imul(h^(y*31+x*17),16777619);on=(h&1)===1;}if(on)r+=`<rect x="${(x*s).toFixed(1)}" y="${(y*s).toFixed(1)}" width="${(s+.3).toFixed(1)}" height="${(s+.3).toFixed(1)}" fill="#000"/>`;}return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${size} ${size}" width="${size}" height="${size}" class="rounded-xl bg-white p-1.5 border block">${r}</svg>`;}
    function makeSampleQRDataUrl(seed){return 'data:image/svg+xml;charset=utf-8,'+encodeURIComponent(generateQRSVG(seed,200));}
    function makeCarSVG(label,colorHex,plate){const svg=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 340"><rect width="600" height="340" fill="#E5E7EB"/><g transform="translate(70,76)"><path d="M40 148 L72 95 L150 52 L310 52 L388 95 L425 130 L425 162 L40 162 Z" fill="${colorHex}" stroke="#111" stroke-width="4"/><circle cx="118" cy="162" r="30" fill="#111"/><circle cx="342" cy="162" r="30" fill="#111"/><rect x="190" y="132" width="80" height="22" rx="4" fill="#FFF" stroke="#111" stroke-width="2"/><text x="230" y="147" font-family="monospace" font-size="11" font-weight="800" text-anchor="middle">${plate}</text></g><rect x="18" y="18" rx="12" width="130" height="28" fill="#000000CC"/><text x="32" y="37" font-family="Inter,sans-serif" font-size="12" font-weight="700" fill="#FFF">${label}</text></svg>`;return 'data:image/svg+xml;charset=utf-8,'+encodeURIComponent(svg);}
    function buildVehicle(brand,model,year,color,colorHex,plate,features){return{id:'veh-'+plate,brand,model,year,color,colorHex,plate,features,photos:{front:makeCarSVG('Frente',colorHex,plate),side:makeCarSVG('Lateral',colorHex,plate),interior:makeCarSVG('Interior',colorHex,plate)}};}
    function genE2E(p='D'){return `${p}${new Date().getFullYear()}${Math.floor(100000000+Math.random()*899999999)}`;}
    function genPIN(){return String(Math.floor(1000+Math.random()*9000));}

    /*************************************************************************
     * 3. CAMADA UNIFICADA window.RotaCarMap
     *************************************************************************/
    const RotaCarMap = {
      engine: 'gmaps-embed',
      homeView: 'google',
      pubView: 'google',
      satType: 'm',
      gmapsReady: false,
      gmapsFailed: false,
      lHome: null, lHomeLayers: [],
      lPub: null, lPubLayers: [],
      gHome: null, gHomeOverlays: [],
      gPub: null, gPubOverlays: [],
      getApiKey() {
        const qp = new URLSearchParams(location.search).get('gmapsKey');
        if (qp && qp.trim()) return qp.trim();
        try { const s = localStorage.getItem(GMAPS_STORAGE_KEY); if (s && s.trim()) return s.trim(); } catch(e){}
        return (DEFAULT_GOOGLE_MAPS_API_KEY || '').trim();
      },
      loadGoogleMapsJS(key) {
        return new Promise((resolve) => {
          if (!key) return resolve(false);
          if (window.google?.maps && !this.gmapsFailed) { this.gmapsReady = true; this.engine = 'gmaps-js'; return resolve(true); }
          window.__rcGmapsReady = () => {
            this.gmapsReady = true; this.gmapsFailed = false; this.engine = 'gmaps-js';
            this.syncHomeLayers(); this.syncPubLayers(); renderHomeMap(); renderPubMap();
            resolve(true);
          };
          window.gm_authFailure = () => {
            this.gmapsFailed = true; this.gmapsReady = false; this.engine = 'gmaps-embed';
            this.syncHomeLayers(); this.syncPubLayers(); renderHomeMap();
            showToast('Chave Google Maps inválida. Mantendo Google Maps automático (Embed).', 'info');
            resolve(false);
          };
          const old = document.getElementById('rc-gmaps-js');
          if (old) old.remove();
          const s = document.createElement('script');
          s.id = 'rc-gmaps-js'; s.async = true;
          s.src = `https://maps.googleapis.com/maps/api/js?key=${encodeURIComponent(key)}&loading=async&language=pt-BR&region=BR&libraries=places,geometry&callback=__rcGmapsReady`;
          s.onerror = () => { this.gmapsFailed = true; this.engine = 'gmaps-embed'; resolve(false); };
          document.head.appendChild(s);
          setTimeout(() => { if (!this.gmapsReady) resolve(false); }, 6000);
        });
      },
      syncHomeLayers() {
        const usePins = (this.homeView === 'pins');
        const useJS = (!usePins && this.gmapsReady && !this.gmapsFailed);
        const useEmbed = (!usePins && !useJS);
        document.getElementById('gmaps-js-home')?.classList.toggle('hidden', !useJS);
        document.getElementById('gmaps-embed-home')?.classList.toggle('hidden', !useEmbed);
        document.getElementById('leaflet-home')?.classList.toggle('hidden', !usePins);
        document.getElementById('btn-home-sat')?.classList.toggle('hidden', usePins);
        document.getElementById('btn-engine-gmaps').className = `px-2.5 py-1 rounded-full transition ${!usePins ? 'bg-[#1A73E8] text-white' : 'text-gray-700 hover:bg-gray-100'}`;
        document.getElementById('btn-engine-pins').className = `px-2.5 py-1 rounded-full transition ${usePins ? 'bg-black text-white' : 'text-gray-700 hover:bg-gray-100'}`;
      },
      syncPubLayers() {
        const usePins = (this.pubView === 'pins');
        const useJS = (!usePins && this.gmapsReady && !this.gmapsFailed);
        const useEmbed = (!usePins && !useJS);
        document.getElementById('gmaps-js-pub')?.classList.toggle('hidden', !useJS);
        document.getElementById('gmaps-embed-pub')?.classList.toggle('hidden', !useEmbed);
        document.getElementById('leaflet-pub')?.classList.toggle('hidden', !usePins);
        document.getElementById('pub-mode-gmaps').className = `px-2 py-0.5 rounded-full ${!usePins ? 'bg-[#1A73E8] text-white' : 'text-gray-600'}`;
        document.getElementById('pub-mode-pins').className = `px-2 py-0.5 rounded-full ${usePins ? 'bg-black text-white' : 'text-gray-600'}`;
      }
    };
    window.RotaCarMap = RotaCarMap;

    function setHomeMapMode(m) { RotaCarMap.homeView = m; RotaCarMap.syncHomeLayers(); if (m === 'pins') initLeafletHome(); renderHomeMap(); }
    function setPubMapMode(m) { RotaCarMap.pubView = m; RotaCarMap.syncPubLayers(); if (m === 'pins') initLeafletPub(); renderPubMap(); }
    function toggleHomeSatellite() {
      RotaCarMap.satType = RotaCarMap.satType === 'm' ? 'k' : 'm';
      document.getElementById('btn-home-sat').textContent = RotaCarMap.satType === 'k' ? 'Mapa' : 'Satélite';
      if (RotaCarMap.gHome) RotaCarMap.gHome.setMapTypeId(RotaCarMap.satType === 'k' ? 'hybrid' : 'roadmap');
      renderHomeMap();
    }
    function openGMapsConfigModal() {
      document.getElementById('gmaps-key-input').value = RotaCarMap.getApiKey();
      const b = document.getElementById('gmaps-status-banner');
      if (RotaCarMap.gmapsReady && !RotaCarMap.gmapsFailed) {
        b.className = 'rounded-xl p-3 text-xs font-semibold border bg-emerald-50 border-emerald-200 text-emerald-800';
        b.textContent = 'Status: Google Maps Oficial (JS API) ativo.';
      } else {
        b.className = 'rounded-xl p-3 text-xs font-semibold border bg-blue-50 border-blue-200 text-[#1A73E8]';
        b.textContent = 'Status: Google Maps Automático (Embed sem chave) ativo desde a abertura.';
      }
      document.getElementById('gmaps-config-modal').classList.remove('hidden');
    }
    async function saveGMapsKey() {
      const k = document.getElementById('gmaps-key-input').value.trim();
      if (!k) { showToast('Informe uma chave AIza...', 'red'); return; }
      try { localStorage.setItem(GMAPS_STORAGE_KEY, k); } catch(e){}
      RotaCarMap.gmapsFailed = false;
      const ok = await RotaCarMap.loadGoogleMapsJS(k);
      showToast(ok ? 'Google Maps JS API oficial ativada!' : 'Chave não validada; mantendo Google Maps Embed.', ok ? 'success' : 'info');
      if (ok) closeModal('gmaps-config-modal');
    }
    async function testGMapsKey() {
      const k = document.getElementById('gmaps-key-input').value.trim();
      if (!k) { showToast('Digite uma chave para testar.', 'red'); return; }
      const ok = await RotaCarMap.loadGoogleMapsJS(k);
      showToast(ok ? '✓ Chave válida!' : 'Não foi possível validar a chave.', ok ? 'success' : 'red');
    }
    function clearGMapsKey() {
      try { localStorage.removeItem(GMAPS_STORAGE_KEY); } catch(e){}
      document.getElementById('gmaps-key-input').value = '';
      RotaCarMap.gmapsReady = false; RotaCarMap.gmapsFailed = false; RotaCarMap.engine = 'gmaps-embed';
      RotaCarMap.syncHomeLayers(); RotaCarMap.syncPubLayers(); renderHomeMap(); renderPubMap();
      showToast('Chave removida. Usando Google Maps automático (Embed).', 'info');
      closeModal('gmaps-config-modal');
    }

    /*************************************************************************
     * 4. ESTADO GLOBAL + 8 VIAGENS DINÂMICAS
     *************************************************************************/
    const STORAGE_KEY = 'rotacar_v12_export_fix';
    let state = null, filters = { pix: false, parcel: false };
    let selectedRideId = null, lastPulseKey = null, activeThreadId = null;
    let checkoutCtx = null, refuseBookingId = null, reviewCtx = null;
    let driverWizStep = 1, driverWizDraft = null, tripsRole = 'passenger', payFilter = 'all', sosInterval = null;
    let pubEmbedDebounce = null;
    let pubModel = { origin:{city:'Caicó',lat:-6.4581,lng:-37.0978,date:'',time:''}, stops:[], dest:{city:'Currais Novos',lat:-6.2611,lng:-36.5094,date:'',time:'',timeManualOverride:false,sugDate:'',sugTime:''}, segments:[], totalPriceManual:null, routeMethod:'haversine', mapPickerTarget:null };

    function makeStops(baseMs, offsetMin, specs){
      let cur = baseMs + offsetMin * 60000;
      return specs.map(([city, addMin])=>{ cur += (addMin||0)*60000; const dt = new Date(cur); return { city, date: toDateStr(dt), time: toTimeStr(dt) }; });
    }
    function buildInitialState(){
      const now = Date.now();
      const vJoao = buildVehicle('Geely','EX2 Max',2026,'Branco','#FFFFFF','QGK4E19',['Ar-condicionado','Elétrico','USB-C']);
      const vMariana = buildVehicle('VW','Nivus Highline',2025,'Cinza','#5A6270','MRN8B14',['Ar-condicionado','Porta-malas G']);
      const vCarlos = buildVehicle('Chevrolet','Onix Plus',2024,'Preto','#111111','RNX3A55',['Ar-condicionado','Wi-Fi']);
      const vLucia = buildVehicle('Fiat','Fastback',2025,'Prata','#9CA3AF','FBT2C88',['Ar-condicionado','USB']);
      const vPedro = buildVehicle('Toyota','Corolla',2024,'Branco','#F8FAFC','TOY9D11',['Ar-condicionado','Conforto']);
      const pixJoao = { acceptsPix:true,type:'phone',key:'(84) 99912-3456',holder:'João Silva',bank:'Nubank',city:'Caicó',qrImageDataUrl:makeSampleQRDataUrl('JOAO-NB') };
      const pixMariana = { acceptsPix:true,type:'email',key:'mariana@email.com',holder:'Mariana Dantas',bank:'Inter',city:'Currais Novos',qrImageDataUrl:makeSampleQRDataUrl('MARIANA-INT') };
      const pixCarlos = { acceptsPix:true,type:'cpf',key:'529.982.247-25',holder:'Carlos Medeiros',bank:'Banco do Brasil',city:'Acari',qrImageDataUrl:makeSampleQRDataUrl('CARLOS-BB') };
      const rides = [
        { id:'ride-1',driverName:'João Silva',acceptParcels:true,acceptMode:'manual',vehicle:'Geely EX2 Max 2026',plate:'QGK4E19',vehicleData:vJoao,pix:pixJoao,totalSeats:3,stops:makeStops(now,30,[['Caicó',0],['Acari',45],['Currais Novos',35]]),prices:{'0-1':18,'1-2':15,'0-2':33},seats:[{id:1,segments:['bk-1','bk-1']},{id:2,segments:['bk-2','bk-2']},{id:3,segments:[null,null]}] },
        { id:'ride-2',driverName:'Mariana Dantas',acceptParcels:true,acceptMode:'manual',vehicle:'VW Nivus Highline 2025',plate:'MRN8B14',vehicleData:vMariana,pix:pixMariana,totalSeats:3,stops:makeStops(now,95,[['Caicó',0],['Currais Novos',75],['Santa Cruz',55],['Natal',105]]),prices:{'0-1':33,'0-2':52,'0-3':79,'1-2':22,'1-3':49,'2-3':29},seats:[{id:1,segments:[null,null,null]},{id:2,segments:['bk-3',null,null]},{id:3,segments:[null,null,null]}] },
        { id:'ride-3',driverName:'Pedro Alves',acceptParcels:true,acceptMode:'auto',vehicle:'Toyota Corolla 2024',plate:'TOY9D11',vehicleData:vPedro,pix:pixCarlos,totalSeats:3,stops:makeStops(now,-75,[['Patos',0],['Caicó',70],['Acari',45]]),prices:{'0-1':25,'1-2':18,'0-2':40},seats:[{id:1,segments:[null,null]},{id:2,segments:[null,null]},{id:3,segments:['bk-4',null]}] },
        { id:'ride-4',driverName:'Lucia Ferreira',acceptParcels:true,acceptMode:'auto',vehicle:'Fiat Fastback 2025',plate:'FBT2C88',vehicleData:vLucia,pix:pixMariana,totalSeats:3,stops:makeStops(now,135,[['Currais Novos',0],['Lagoa Nova',25],['Caicó',70]]),prices:{'0-1':12,'1-2':24,'0-2':33},seats:[{id:1,segments:[null,null]},{id:2,segments:[null,null]},{id:3,segments:[null,null]}] },
        { id:'ride-5',driverName:'Carlos Medeiros',acceptParcels:false,acceptMode:'auto',vehicle:'Chevrolet Onix Plus 2024',plate:'RNX3A55',vehicleData:vCarlos,pix:pixCarlos,totalSeats:4,stops:makeStops(now,170,[['Natal',0],['Assú',155],['Mossoró',65]]),prices:{'0-1':58,'1-2':22,'0-2':75},seats:[{id:1,segments:[null,null]},{id:2,segments:[null,null]},{id:3,segments:[null,null]},{id:4,segments:[null,null]}] },
        { id:'ride-6',driverName:'João Silva',acceptParcels:true,acceptMode:'manual',vehicle:'Geely EX2 Max 2026',plate:'QGK4E19',vehicleData:vJoao,pix:pixJoao,totalSeats:3,stops:makeStops(now,210,[['Acari',0],['Cruzeta',22],['Caicó',28]]),prices:{'0-1':10,'1-2':12,'0-2':18},seats:[{id:1,segments:[null,null]},{id:2,segments:[null,null]},{id:3,segments:[null,null]}] },
        { id:'ride-7',driverName:'Mariana Dantas',acceptParcels:true,acceptMode:'auto',vehicle:'VW Nivus Highline 2025',plate:'MRN8B14',vehicleData:vMariana,pix:pixMariana,totalSeats:3,stops:makeStops(now,405,[['Caicó',0],['Acari',45],['Currais Novos',35]]),prices:{'0-1':18,'1-2':15,'0-2':33},seats:[{id:1,segments:[null,null]},{id:2,segments:[null,null]},{id:3,segments:[null,null]}] },
        { id:'ride-8',driverName:'Carlos Medeiros',acceptParcels:true,acceptMode:'manual',vehicle:'Chevrolet Onix Plus 2024',plate:'RNX3A55',vehicleData:vCarlos,pix:pixCarlos,totalSeats:3,stops:makeStops(now,1080,[['Caicó',0],['Natal',230]]),prices:{'0-1':79},seats:[{id:1,segments:[null]},{id:2,segments:[null]},{id:3,segments:[null]}] }
      ];
      return {
        currentTab:'buscar',
        userProfile:{name:'Ana Beatriz Souza',whatsapp:'(84) 99988-1122',email:'ana.souza@email.com',pixRefundKey:'(84) 99988-1122'},
        driverProfile:{name:'João Silva',pix:pixJoao},
        myVehicles:[vJoao],
        policyAccepted:false,
        trustedContacts:[{name:'Beatriz Mãe',rel:'Mãe',phone:'5584999001122'}],
        reports:[],
        reviewsByDriver:{'João Silva':[{stars:5,text:'Muito pontual, carro elétrico silencioso.'}],'Mariana Dantas':[{stars:4.9,text:'Excelente direção.'}]},
        rides,
        bookings:[
          {id:'bk-1',rideId:'ride-1',seatId:1,originIdx:0,destIdx:2,passengerName:'Marcos Vinicius',price:33,pin:'4102',pickup:'Rodoviária de Caicó',dropoff:'Rodoviária de Currais Novos',status:'confirmada',payMethod:'pix',payStatus:'Pix Confirmado',txnId:'RC-104821',refundPixKey:'(84) 99100-2200'},
          {id:'bk-2',rideId:'ride-1',seatId:2,originIdx:0,destIdx:2,passengerName:'Luciana Rocha',price:33,pin:'7834',pickup:'Rodoviária de Caicó',dropoff:'Currais Novos',status:'confirmada',payMethod:'driver',payStatus:'Pagar ao motorista',txnId:'DIR-109912',refundPixKey:'(84) 99200-3300'},
          {id:'bk-3',rideId:'ride-2',seatId:2,originIdx:0,destIdx:1,passengerName:'Ana Beatriz Souza',price:33,pin:null,pickup:'Caicó',dropoff:'Currais Novos',status:'pendente',payMethod:'pix',payStatus:'Pix Pago — Em análise',txnId:'RC-204118',refundPixKey:'(84) 99988-1122'}
        ],
        transactions:[
          {id:'RC-104821',route:'Caicó → Currais Novos',method:'Pix Direto',amount:33,status:'Pix Confirmado',bookingId:'bk-1',date:todayStr()},
          {id:'DIR-109912',route:'Caicó → Currais Novos',method:'Ao motorista',amount:33,status:'Pagar ao motorista',bookingId:'bk-2',date:todayStr()},
          {id:'RC-204118',route:'Caicó → Currais Novos',method:'Pix Direto',amount:33,status:'Pix Pago — Em análise',bookingId:'bk-3',date:todayStr()}
        ],
        routeHistory:[{id:'PER-2026-0001',refId:'ride-1',type:'Publicada',status:'Agendada',driverName:'João Silva',totalSeats:3,stops:rides[0].stops,km:86,duration:'1h 20m',amount:33}],
        notifications:[{id:'ntf-1',title:'Kit GitHub corrigido',body:'Use Copiar código ou Ver no modal Marca para colar direto no GitHub pelo celular.',time:'Agora',unread:false}],
        auctions:[{id:'auc-1',origin:'Acari',dest:'Currais Novos',maxPrice:22,bids:[{driverName:'João Silva',amount:15}]}],
        parcels:[{code:'RC-849201',rideId:'ride-2',origin:'Caicó',dest:'Currais Novos',desc:'Documentos',pin:'5824',status:'Em trânsito'}],
        chats:[{id:'thr-1',title:'João Silva • Caicó → Currais Novos',driverName:'João Silva',unread:1,messages:[{sender:'other',type:'text',text:'Olá! Saída confirmada em breve de Caicó.'}]}]
      };
    }
    function loadState(){
      try {
        ['rotacar_cards','rotacar_clean_v5','rotacar_pix_v6','rotacar_pix_driver_v7','rotacar_pix_approval_v8','rotacar_publish_history_v9','rotacar_calc_v10','rotacar_v10_gmaps_state','rotacar_v11_auto_gmaps'].forEach(k=>localStorage.removeItem(k));
        const r=localStorage.getItem(STORAGE_KEY);
        if(r){const p=JSON.parse(r);if(p?.rides?.length){delete p.cards;return p;}}
      } catch(e){}
      return buildInitialState();
    }
    function saveState(){try{localStorage.setItem(STORAGE_KEY,JSON.stringify(state));}catch(e){}}
    function resetDemo(){localStorage.removeItem(STORAGE_KEY);state=buildInitialState();selectedRideId=null;lastPulseKey=null;initSearchTimeToNow();saveState();renderAll();showToast('Demo restaurada!','success');}

    /*************************************************************************
     * 5. BUSCA ±4H + SINCRONIZAÇÃO AUTOMÁTICA COM GOOGLE MAPS
     *************************************************************************/
    function initSearchTimeToNow(){const dt=roundNext15Min(new Date());document.getElementById('search-date').value=toDateStr(dt);document.getElementById('search-time').value=toTimeStr(dt);document.getElementById('search-window').value='4';}
    function setSearchQuickTime(m){const now=new Date();let dt=roundNext15Min(now);if(m==='+1h')dt=new Date(dt.getTime()+3600000);else if(m==='+2h')dt=new Date(dt.getTime()+7200000);else if(m==='20:00'){dt=new Date(now);dt.setHours(20,0,0,0);}else if(m==='tomorrow07'){dt=new Date(now.getTime()+86400000);dt.setHours(7,0,0,0);}document.getElementById('search-date').value=toDateStr(dt);document.getElementById('search-time').value=toTimeStr(dt);applySearch();}
    function useGPSForSearchOrigin(){document.getElementById('search-origin').value='Ponta Negra';applySearch();showToast('📍 Origem: Ponta Negra, Natal','info');}
    function swapSearchCities(){const o=document.getElementById('search-origin'),d=document.getElementById('search-dest');[o.value,d.value]=[d.value,o.value];applySearch();}
    function quickSearch(o,d){document.getElementById('search-origin').value=o;document.getElementById('search-dest').value=d;applySearch();}
    function toggleFilter(k){filters[k]=!filters[k];document.getElementById('filter-'+k).className=`px-2.5 py-1 rounded-full text-[10px] font-bold border ${filters[k]?'bg-black text-white border-black':'bg-white border-gray-300'}`;applySearch();}
    function findStopIndex(r,c){return c?r.stops.findIndex(s=>normTxt(s.city).includes(normTxt(c))):-1;}
    function isSeatFree(s,oi,di){if(oi<0||di<=oi)return false;for(let k=oi;k<di;k++)if(s.segments[k]!==null)return false;return true;}
    function getFreeSeats(r,oi,di){return r.seats.filter(s=>isSeatFree(s,oi,di));}
    function getPrice(r,oi,di){return r.prices?.[`${oi}-${di}`]??Math.max(1,di-oi)*15;}
    function analyzeDriver(name){const revs=state.reviewsByDriver[name]||[],sum=revs.reduce((s,x)=>s+Number(x.stars||5),0),rating=(5*4.8+sum)/(5+revs.length);return{rating:Math.round(rating*100)/100,count:revs.length};}

    let lastSearchData = null;
    function computeSearchMatches(){
      const qO=document.getElementById('search-origin')?.value.trim()||'';
      const qD=document.getElementById('search-dest')?.value.trim()||'';
      const sDate=document.getElementById('search-date')?.value||todayStr();
      const sTime=document.getElementById('search-time')?.value||toTimeStr(roundNext15Min(new Date()));
      const winH=Math.min(4,Math.max(1,Number(document.getElementById('search-window')?.value||4)));
      const showOut=!!document.getElementById('search-show-outside')?.checked;
      const searchMs=parseDT(sDate,sTime)?.getTime()||Date.now();
      const winMs=winH*3600000;
      const inWindow=[],outside=[];
      state.rides.forEach(ride=>{
        if(filters.pix&&!ride.pix?.acceptsPix)return;
        if(filters.parcel&&!ride.acceptParcels)return;
        const oi=qO?findStopIndex(ride,qO):0;
        const di=qD?findStopIndex(ride,qD):ride.stops.length-1;
        if(oi<0||di<0||oi>=di)return;
        const boardStop=ride.stops[oi],boardMs=parseDT(boardStop.date||todayStr(),boardStop.time||'08:00')?.getTime()||searchMs;
        const diffMs=boardMs-searchMs,absDiffMs=Math.abs(diffMs),within=absDiffMs<=winMs;
        const freeSeats=getFreeSeats(ride,oi,di);
        const hasPending=ride.seats.some(s=>{for(let k=oi;k<di;k++){const b=state.bookings.find(x=>x.id===s.segments[k]);if(b?.status==='pendente')return true;}return false;});
        const item={ride,oi,di,freeSeats,price:getPrice(ride,oi,di),boardStop,diffMs,absDiffMs,within,deltaLabel:fmtTimeDelta(diffMs),markerTone:!within?'muted':((freeSeats.length<=1||hasPending)?'amber':(absDiffMs<=3600000?'emerald':'black'))};
        if(within)inWindow.push(item);else outside.push(item);
      });
      inWindow.sort((a,b)=>a.absDiffMs-b.absDiffMs);outside.sort((a,b)=>a.absDiffMs-b.absDiffMs);
      return{visible:showOut?[...inWindow,...outside]:inWindow,inWindow,outside,winH,sTime,rangeLabel:`${toTimeStr(new Date(searchMs-winMs))}–${toTimeStr(new Date(searchMs+winMs))}`,showOut};
    }

    function applySearch(){lastSearchData=computeSearchMatches();renderSearchResults();renderMapStrip();renderHomeMap();}

    function renderSearchResults(){
      const d=lastSearchData||computeSearchMatches();
      const extra=d.outside.length>0&&!d.showOut?` · <button onclick="document.getElementById('search-show-outside').checked=true;applySearch();" class="text-[#1A73E8] font-bold hover:underline">${d.outside.length} fora de ±${d.winH}h</button>`:'';
      document.getElementById('search-meta').innerHTML=`🚗 <b>${d.inWindow.length} veículo(s)</b> em <b>±${d.winH}h</b> (${d.rangeLabel})${extra}`;
      if(!d.visible.length){document.getElementById('search-results').innerHTML=`<div class="bg-white rounded-2xl p-6 border text-center text-xs"><div class="font-extrabold">Nenhum veículo em ±${d.winH}h</div><button onclick="switchTab('leilao')" class="mt-2 px-3 py-1.5 rounded-xl bg-black text-white font-bold">Criar Leilão Reverso</button></div>`;return;}
      document.getElementById('search-results').innerHTML=d.visible.map(item=>{
        const {ride,oi,di,freeSeats,price,deltaLabel,within,markerTone}=item;
        const ai=analyzeDriver(ride.driverName),sel=selectedRideId===ride.id;
        const bCls=markerTone==='emerald'?'bg-emerald-50 text-emerald-700 border-emerald-200':(markerTone==='amber'?'bg-amber-50 text-amber-800 border-amber-300':(markerTone==='muted'?'bg-gray-100 text-gray-500 border-gray-300':'bg-black text-white border-black'));
        const s3=ride.id==='ride-1'?ride.seats.find(s=>s.id===3):null,l0=s3&&s3.segments[0]===null,l1=s3&&s3.segments[1]===null;
        return `<div id="ride-card-${ride.id}" onclick="selectRide('${ride.id}',true)" class="bg-white rounded-2xl p-4 shadow-sm border transition cursor-pointer space-y-2 ${sel?'border-[#1A73E8] ring-2 ring-blue-500/20':'border-gray-200 hover:border-gray-400'} ${!within?'opacity-65':''}">
          <div class="flex items-start justify-between gap-2">
            <div><div class="flex flex-wrap items-center gap-1.5"><span class="font-extrabold text-base">${ride.stops[oi].time} → ${ride.stops[di].time}</span><span class="px-2 py-0.5 rounded-full text-[10px] font-bold border ${bCls}">${deltaLabel}</span></div><div class="text-xs font-semibold text-gray-500">${ride.stops[oi].city} → ${ride.stops[di].city}</div></div>
            <div class="text-right shrink-0"><div class="font-extrabold text-xl">${fmtBRL(price)}</div><div class="text-[11px] font-bold ${freeSeats.length?'text-emerald-600':'text-red-500'}">${freeSeats.length}/${ride.seats.length} livre(s)</div></div>
          </div>
          <div class="flex items-center justify-between pt-2 border-t border-gray-100 text-xs gap-2">
            <div class="truncate"><b>${ride.driverName}</b> · ★ ${ai.rating.toFixed(2)}<div class="text-[10px] text-gray-500 truncate">${ride.vehicle} · ${ride.plate}</div></div>
            <div class="flex gap-1 shrink-0"><a href="${gmapsDirURL(ride.stops[oi].city,ride.stops[di].city)}" target="_blank" rel="noopener" onclick="event.stopPropagation()" class="px-2 py-1 rounded-lg bg-blue-50 text-[#1A73E8] border border-blue-200 text-[10px] font-bold">↗ Maps</a><button onclick="event.stopPropagation();openVehicleModal('${ride.id}')" class="px-2 py-1 rounded-lg bg-gray-100 text-[10px] font-bold">Fotos</button><button onclick="event.stopPropagation();openCheckout('${ride.id}',${oi},${di})" class="px-2.5 py-1 rounded-lg bg-black text-white text-[10px] font-bold">Reservar</button></div>
          </div>
          ${ride.id==='ride-1'?`<div class="p-2 rounded-xl border ${(!l1&&l0)?'bg-emerald-50 border-emerald-500 pulse-free':'bg-amber-50 border-amber-200'} flex flex-wrap items-center justify-between gap-2 text-[10px] font-bold"><span>${(!l1&&l0)?'✅ Caicó → Acari continua LIVRE no Assento 3!':'⚡ Teste reserva parcial (Assento 3):'}</span>${l1?`<button onclick="event.stopPropagation();openCheckout('ride-1',1,2,3)" class="px-2.5 py-1 rounded-lg bg-black text-white">Testar Exemplo: Acari → Currais Novos</button>`:''}${(!l1&&l0)?`<button onclick="event.stopPropagation();openCheckout('ride-1',0,1,3)" class="px-2.5 py-1 rounded-lg bg-emerald-500 text-white">Reservar Caicó → Acari</button>`:''}</div>`:''}
        </div>`;
      }).join('');
    }

    function renderMapStrip(){
      const d=lastSearchData||computeSearchMatches();
      const box=document.getElementById('map-vehicle-strip');
      if(!box)return;
      if(!d.visible.length){box.innerHTML='';return;}
      box.innerHTML=d.visible.map(item=>{
        const {ride,oi,di,price,boardStop,markerTone}=item;
        const dot=markerTone==='emerald'?'bg-emerald-500':(markerTone==='amber'?'bg-amber-400':(markerTone==='muted'?'bg-gray-400':'bg-black'));
        const sel=selectedRideId===ride.id;
        return `<button type="button" onclick="selectRide('${ride.id}',true)" class="btn-tap shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-[11px] font-bold shadow-md border backdrop-blur transition ${sel?'bg-black text-white border-[#1A73E8] ring-2 ring-blue-400':'bg-white/95 text-black border-gray-200 hover:bg-white'} ${markerTone==='muted'?'border-dashed opacity-75':''}">
          <span class="w-2.5 h-2.5 rounded-full ${dot} shrink-0"></span>
          <span>🚗 ${ride.driverName.split(' ')[0]} · ${ride.stops[oi].city.split(' ')[0]}→${ride.stops[di].city.split(' ')[0]} · ${fmtBRL(price).replace(',00','')} · ${boardStop.time}</span>
        </button>`;
      }).join('');
    }

    function selectRide(rideId, openCard=true){
      selectedRideId=rideId; renderSearchResults(); renderMapStrip(); renderHomeMap();
      const d=lastSearchData||computeSearchMatches();
      const item=d.visible.find(x=>x.ride.id===rideId);
      if(openCard&&item) renderMapVehicleCard(item);
    }

    function renderMapVehicleCard(item){
      const box=document.getElementById('map-vehicle-card');
      if(!item){box.classList.add('hidden');return;}
      const {ride,oi,di,freeSeats,price,deltaLabel}=item;
      const ai=analyzeDriver(ride.driverName);
      box.innerHTML=`
        <div class="flex items-start justify-between gap-2 mb-2">
          <div class="flex items-center gap-2 min-w-0">
            <img src="${ride.vehicleData.photos.front}" class="w-12 h-9 rounded-lg object-cover border shrink-0 bg-gray-100" alt="${ride.vehicle}"/>
            <div class="min-w-0"><div class="font-extrabold text-xs truncate">${ride.driverName} · ★ ${ai.rating.toFixed(2)}</div><div class="text-[10px] text-gray-500 truncate">${ride.vehicle} · ${ride.plate}</div></div>
          </div>
          <button onclick="document.getElementById('map-vehicle-card').classList.add('hidden')" class="w-6 h-6 rounded-full bg-gray-100 text-[11px] font-bold">✕</button>
        </div>
        <div class="flex items-center justify-between text-xs mb-2"><span class="font-bold">${ride.stops[oi].city} → ${ride.stops[di].city}</span><span class="font-extrabold text-sm">${fmtBRL(price)}</span></div>
        <div class="flex items-center gap-2 text-[10px] text-gray-600 mb-2.5"><span class="px-1.5 py-0.5 rounded bg-emerald-50 text-emerald-700 font-bold border border-emerald-200">${deltaLabel}</span><span>${freeSeats.length}/${ride.seats.length} vagas</span></div>
        <div class="grid grid-cols-4 gap-1.5 text-[10px] font-bold">
          <button onclick="openCheckout('${ride.id}',${oi},${di})" class="col-span-2 py-2 rounded-xl bg-black text-white">Reservar trecho</button>
          <a href="${gmapsDirURL(ride.stops[oi].city,ride.stops[di].city)}" target="_blank" rel="noopener" class="py-2 rounded-xl bg-blue-50 text-[#1A73E8] border border-blue-200 text-center">↗ Maps</a>
          <button onclick="openVehicleModal('${ride.id}')" class="py-2 rounded-xl bg-gray-100 border">Fotos</button>
        </div>`;
      box.classList.remove('hidden');
    }

    function renderHomeMap(){
      RotaCarMap.syncHomeLayers();
      const d=lastSearchData||computeSearchMatches();
      const target=d.visible.find(x=>x.ride.id===selectedRideId)||d.inWindow[0]||d.visible[0];
      const orig=target?target.ride.stops[target.oi].city:(document.getElementById('search-origin')?.value.trim()||'Caicó');
      const dest=target?target.ride.stops[target.di].city:(document.getElementById('search-dest')?.value.trim()||'Currais Novos');
      if(RotaCarMap.homeView==='google'&&!(RotaCarMap.gmapsReady&&!RotaCarMap.gmapsFailed)){
        setIframeSrcSafe('gmaps-embed-home', gmapsEmbedRouteURL(orig, dest, RotaCarMap.satType), 'home-map-loading'); return;
      }
      if(RotaCarMap.homeView==='google'&&RotaCarMap.gmapsReady&&window.google?.maps){
        if(!RotaCarMap.gHome) RotaCarMap.gHome=new google.maps.Map(document.getElementById('gmaps-js-home'),{center:{lat:-6.36,lng:-36.56},zoom:8,streetViewControl:false});
        RotaCarMap.gHomeOverlays.forEach(o=>o.setMap(null)); RotaCarMap.gHomeOverlays=[];
        const bounds=new google.maps.LatLngBounds();
        d.visible.forEach(it=>{
          const a=resolveCoord(it.ride.stops[it.oi].city)||CITIES['Caicó'],b=resolveCoord(it.ride.stops[it.di].city)||CITIES['Currais Novos'];
          bounds.extend(a); bounds.extend(b);
          const pl=new google.maps.Polyline({path:[a,b],strokeColor:it.ride.id===selectedRideId?'#1A73E8':'#10B981',strokeWeight:5,map:RotaCarMap.gHome});
          pl.addListener('click',()=>selectRide(it.ride.id,true)); RotaCarMap.gHomeOverlays.push(pl);
          const mk=new google.maps.Marker({position:a,map:RotaCarMap.gHome,label:it.ride.stops[it.oi].time.slice(0,5)});
          mk.addListener('click',()=>selectRide(it.ride.id,true)); RotaCarMap.gHomeOverlays.push(mk);
        });
        if(d.visible.length) RotaCarMap.gHome.fitBounds(bounds);
        return;
      }
      if(RotaCarMap.homeView==='pins'&&RotaCarMap.lHome&&window.L){
        RotaCarMap.lHomeLayers.forEach(l=>RotaCarMap.lHome.removeLayer(l)); RotaCarMap.lHomeLayers=[];
        const pts=[];
        d.visible.forEach(it=>{
          for(let k=0;k<it.ride.stops.length-1;k++){
            const a=resolveCoord(it.ride.stops[k].city)||CITIES['Caicó'],b=resolveCoord(it.ride.stops[k+1].city)||CITIES['Acari'];
            const free=getFreeSeats(it.ride,k,k+1).length;
            const col=it.ride.id===selectedRideId?'#1A73E8':(free===0?'#EF4444':(free<it.ride.seats.length?'#F59E0B':'#10B981'));
            RotaCarMap.lHomeLayers.push(L.polyline([[a.lat,a.lng],[b.lat,b.lng]],{color:col,weight:5}).on('click',()=>selectRide(it.ride.id,true)).addTo(RotaCarMap.lHome));
          }
          const p=resolveCoord(it.boardStop.city)||CITIES['Caicó']; pts.push([p.lat,p.lng]);
          const bg=it.markerTone==='emerald'?'#10B981':(it.markerTone==='amber'?'#F59E0B':'#000');
          RotaCarMap.lHomeLayers.push(L.marker([p.lat,p.lng],{icon:L.divIcon({className:'',html:`<div class="rc-pin" style="background:${bg};color:${it.markerTone==='amber'?'#000':'#FFF'}">${it.boardStop.time}·${fmtBRL(it.price).replace(',00','')}</div>`})}).on('click',()=>selectRide(it.ride.id,true)).addTo(RotaCarMap.lHome));
        });
        if(pts.length) RotaCarMap.lHome.fitBounds(L.latLngBounds(pts),{padding:[40,40],maxZoom:11});
      }
    }
    function initLeafletHome(){if(RotaCarMap.lHome||!window.L)return;RotaCarMap.lHome=L.map('leaflet-home').setView([-6.36,-36.56],8);L.tileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png').addTo(RotaCarMap.lHome);}
    function toggleMobileMapSize(){const el=document.getElementById('home-map-container'),btn=document.getElementById('btn-expand-map'),big=el.classList.toggle('h-[500px]');el.classList.toggle('h-[320px]',!big);btn.textContent=big?'⤡ Recolher':'⤢ Expandir';setTimeout(()=>RotaCarMap.lHome?.invalidateSize(),200);}
    function openVehicleModal(id){const r=state.rides.find(x=>x.id===id);if(!r)return;const v=r.vehicleData;document.getElementById('vm-title').textContent=`${v.brand} ${v.model} ${v.year}`;document.getElementById('vm-body').innerHTML=`<img src="${v.photos.front}" class="w-full h-44 object-cover rounded-2xl border bg-gray-100"/><div class="grid grid-cols-3 gap-2"><img src="${v.photos.front}" class="h-16 w-full object-cover rounded-lg border"/><img src="${v.photos.side}" class="h-16 w-full object-cover rounded-lg border"/><img src="${v.photos.interior}" class="h-16 w-full object-cover rounded-lg border"/></div><div class="text-xs bg-gray-50 p-3 rounded-xl border">Cor: <b>${v.color}</b> · Placa: <b class="font-mono">${v.plate}</b> · ${(v.features||[]).join(', ')}</div>`;document.getElementById('vehicle-modal').classList.remove('hidden');}

    /*************************************************************************
     * 6. ABA PUBLICAR
     *************************************************************************/
    function getCalcParams(){return{base:Number(document.getElementById('param-base')?.value??4),perKm:Number(document.getElementById('param-km')?.value??0.30),toll:Number(document.getElementById('param-toll')?.value??0),buffer:Number(document.getElementById('param-buffer')?.value??5),kml:Number(document.getElementById('param-kml')?.value??11),fuel:Number(document.getElementById('param-fuel')?.value??6.19)};}
    function applyTariffProfile(p){const m={eco:[0,0.24],std:[4,0.30],comf:[6,0.40]}[p];document.getElementById('param-base').value=m[0];document.getElementById('param-km').value=m[1];['eco','std','comf'].forEach(k=>{document.getElementById('prof-'+k).className=`py-1.5 rounded-lg border ${k===p?'bg-black text-white':'bg-white'}`;});onParamChange();}
    function onParamChange(t=false){recalcSegmentsGeometryAndPrices(false);if(t)recalcSuggestedTimes(false);renderPublishAll();}
    function getAllPubNodes(){return[pubModel.origin,...pubModel.stops,pubModel.dest];}
    function loadPublishPreset(k){
      const dt=roundNext15Min(new Date(Date.now()+3600000));
      if(k==='natal'){
        pubModel.origin={city:'Ponta Negra',lat:CITIES['Ponta Negra'].lat,lng:CITIES['Ponta Negra'].lng,date:toDateStr(dt),time:toTimeStr(dt)};
        pubModel.stops=[{id:'s1',city:'Santa Cruz',lat:CITIES['Santa Cruz'].lat,lng:CITIES['Santa Cruz'].lng,date:toDateStr(dt),time:'',timeManualOverride:false,sugDate:'',sugTime:''},{id:'s2',city:'Currais Novos',lat:CITIES['Currais Novos'].lat,lng:CITIES['Currais Novos'].lng,date:toDateStr(dt),time:'',timeManualOverride:false,sugDate:'',sugTime:''}];
        pubModel.dest={city:'Caicó',lat:CITIES['Caicó'].lat,lng:CITIES['Caicó'].lng,date:toDateStr(dt),time:'',timeManualOverride:false,sugDate:'',sugTime:''};
      } else {
        pubModel.origin={city:'Caicó',lat:CITIES['Caicó'].lat,lng:CITIES['Caicó'].lng,date:toDateStr(dt),time:toTimeStr(dt)};
        pubModel.stops=[{id:'s1',city:'Acari',lat:CITIES['Acari'].lat,lng:CITIES['Acari'].lng,date:toDateStr(dt),time:'',timeManualOverride:false,sugDate:'',sugTime:''}];
        pubModel.dest={city:'Currais Novos',lat:CITIES['Currais Novos'].lat,lng:CITIES['Currais Novos'].lng,date:toDateStr(dt),time:'',timeManualOverride:false,sugDate:'',sugTime:''};
      }
      pubModel.totalPriceManual=null; syncOriginDestInputs(); recalcSegmentsGeometryAndPrices(true); recalcSuggestedTimes(true); renderPublishAll();
    }
    function syncOriginDestInputs(){document.getElementById('pub-origin-loc').value=pubModel.origin.city;document.getElementById('pub-origin-date').value=pubModel.origin.date;document.getElementById('pub-origin-time').value=pubModel.origin.time;document.getElementById('pub-dest-loc').value=pubModel.dest.city;document.getElementById('pub-dest-date').value=pubModel.dest.date;document.getElementById('pub-dest-time').value=pubModel.dest.time;}
    function recalcSegmentsGeometryAndPrices(reset=false){const n=getAllPubNodes(),p=getCalcParams(),next=[];for(let i=0;i<n.length-1;i++){const km=haversineKm(n[i],n[i+1],1.24),min=estimateLegMinutes(km),sug=Math.max(5,Math.round(p.base+km*p.perKm+(i===0?p.toll:0))),prev=pubModel.segments[i],keep=!reset&&prev&&prev.priceManualOverride;next.push({km,min,sugPrice:sug,price:keep?prev.price:sug,priceManualOverride:!!keep});}pubModel.segments=next;if(reset)pubModel.totalPriceManual=null;}
    function recalcSuggestedTimes(force=false){const n=getAllPubNodes(),p=getCalcParams();let c=parseDT(n[0].date,n[0].time);if(!c)return;for(let i=1;i<n.length;i++){c=new Date(c.getTime()+((pubModel.segments[i-1]?.min||30)+(i>1?p.buffer:0))*60000);n[i].sugDate=toDateStr(c);n[i].sugTime=toTimeStr(c);if(force||!n[i].timeManualOverride){n[i].date=n[i].sugDate;n[i].time=n[i].sugTime;if(force)n[i].timeManualOverride=false;}else{const m=parseDT(n[i].date,n[i].time);if(m)c=m;}}syncOriginDestInputs();}
    function recalcAllTimes(){recalcSuggestedTimes(true);renderPublishAll();}
    function recalcAllPrices(){recalcSegmentsGeometryAndPrices(true);renderPublishAll();}
    function onPublishPointLocChange(t,val){const pt=t===0?pubModel.origin:(t==='dest'?pubModel.dest:pubModel.stops[t-1]);if(!pt)return;pt.city=val;const f=resolveCoord(val);if(f){pt.lat=f.lat;pt.lng=f.lng;}recalcSegmentsGeometryAndPrices(false);recalcSuggestedTimes(false);clearTimeout(pubEmbedDebounce);pubEmbedDebounce=setTimeout(()=>renderPublishAll(),600);}
    function onPublishPointTimeEdit(t){if(t===0){pubModel.origin.date=document.getElementById('pub-origin-date').value;pubModel.origin.time=document.getElementById('pub-origin-time').value;recalcSuggestedTimes(false);}else if(t==='dest'){pubModel.dest.date=document.getElementById('pub-dest-date').value;pubModel.dest.time=document.getElementById('pub-dest-time').value;pubModel.dest.timeManualOverride=true;}else{const s=pubModel.stops[t-1];if(s){s.date=document.getElementById(`pub-stop-date-${t-1}`).value;s.time=document.getElementById(`pub-stop-time-${t-1}`).value;s.timeManualOverride=true;if(document.getElementById('pub-propagate-times').checked)recalcSuggestedTimes(false);}}renderPublishAll();}
    function resetPointTimeToSuggested(t){const pt=t==='dest'?pubModel.dest:pubModel.stops[t-1];if(pt){pt.timeManualOverride=false;recalcSuggestedTimes(false);renderPublishAll();}}
    function addPublishStop(){const c=CITIES['Cruzeta'];pubModel.stops.push({id:'st-'+Date.now(),city:'Cruzeta',lat:c.lat,lng:c.lng,date:pubModel.origin.date,time:'',timeManualOverride:false,sugDate:'',sugTime:''});recalcSegmentsGeometryAndPrices(false);recalcSuggestedTimes(false);renderPublishAll();}
    function removePublishStop(i){pubModel.stops.splice(i,1);recalcSegmentsGeometryAndPrices(false);recalcSuggestedTimes(false);renderPublishAll();}
    function movePublishStop(i,d){const t=i+d;if(t<0||t>=pubModel.stops.length)return;[pubModel.stops[i],pubModel.stops[t]]=[pubModel.stops[t],pubModel.stops[i]];recalcSegmentsGeometryAndPrices(false);recalcSuggestedTimes(false);renderPublishAll();}
    function setSegmentPrice(i,v){const s=pubModel.segments[i];if(!s)return;s.price=Math.max(1,Math.round(Number(v)||1));s.priceManualOverride=s.price!==s.sugPrice;pubModel.totalPriceManual=null;renderPublishAll();}
    function stepSegmentPrice(i,d){const s=pubModel.segments[i];if(s)setSegmentPrice(i,s.price+d);}
    function onTotalPriceManualEdit(v){const n=Math.max(1,Math.round(Number(v)||1));pubModel.totalPriceManual=n;if(document.getElementById('pub-redistribute-total').checked){const free=pubModel.segments.map((s,i)=>s.priceManualOverride?-1:i).filter(i=>i>=0),kmSum=free.reduce((a,i)=>a+(pubModel.segments[i].km||1),0)||1;let acc=0;free.forEach((idx,p)=>{const sh=p===free.length-1?Math.max(1,n-acc):Math.max(1,Math.round(n*(pubModel.segments[idx].km/kmSum)));pubModel.segments[idx].price=sh;acc+=sh;});}renderPublishAll();}
    function resetTotalPriceOverride(){pubModel.totalPriceManual=null;recalcSegmentsGeometryAndPrices(true);renderPublishAll();}
    function useGPSForPublishPoint(t){const pt=t===0?pubModel.origin:(t==='dest'?pubModel.dest:pubModel.stops[t-1]);if(!pt)return;pt.lat=-5.8825;pt.lng=-35.1744;pt.city='Ponta Negra';recalcSegmentsGeometryAndPrices(false);recalcSuggestedTimes(false);syncOriginDestInputs();renderPublishAll();showToast('📍 GPS aplicado!','info');}
    function activateMapPicker(t){pubModel.mapPickerTarget=t;setPubMapMode('pins');showToast('Clique no mapa para posicionar o pino!','info');}
    async function computePublishRouteSmart(){
      const n=getAllPubNodes(),p=getCalcParams(),ctrl=new AbortController(),tm=setTimeout(()=>ctrl.abort(),2500);
      try {
        const res=await fetch(`https://router.project-osrm.org/route/v1/driving/${n.map(x=>`${x.lng},${x.lat}`).join(';')}?overview=false`,{signal:ctrl.signal});
        clearTimeout(tm);
        const data=await res.json(),legs=data?.routes?.[0]?.legs||[];
        if(legs.length===pubModel.segments.length){
          legs.forEach((l,i)=>{const km=Math.max(1,Math.round(l.distance/1000)),min=Math.max(5,Math.round(l.duration/60));pubModel.segments[i].km=km;pubModel.segments[i].min=min;pubModel.segments[i].sugPrice=Math.max(5,Math.round(p.base+km*p.perKm));if(!pubModel.segments[i].priceManualOverride)pubModel.segments[i].price=pubModel.segments[i].sugPrice;});
          pubModel.routeMethod='osrm'; recalcSuggestedTimes(false); renderPublishAll(); showToast('Rota rodoviária obtida via OSRM!','success'); return;
        }
      }catch(e){clearTimeout(tm);}
      pubModel.routeMethod='haversine'; recalcSegmentsGeometryAndPrices(false); recalcSuggestedTimes(false); renderPublishAll(); showToast('Estimativa offline (GPS/Haversine).','info');
    }
    function onPublishSeatsSelectChange(){const isM=document.getElementById('pub-seats-select').value==='more';document.getElementById('pub-seats-custom-wrap').classList.toggle('hidden',!isM);document.getElementById('pub-seats-custom').required=isM;renderPublishAll();}
    function getPublishSeatsCount(){return document.getElementById('pub-seats-select').value==='more'?parseInt(document.getElementById('pub-seats-custom').value,10):parseInt(document.getElementById('pub-seats-select').value,10);}
    function validatePublishRoute(){const n=getAllPubNodes(),errs=[];for(let i=1;i<n.length;i++){const a=parseDT(n[i-1].date,n[i-1].time),b=parseDT(n[i].date,n[i].time);if(a&&b&&b<=a)errs.push(`Horário inválido em "${n[i].city}".`);}const s=getPublishSeatsCount();if(isNaN(s)||s<1||s>60)errs.push('Vagas inválidas (1–60).');return{ok:!errs.length,errs,nodes:n,seats:s};}

    function renderPubMap(){
      RotaCarMap.syncPubLayers();
      const n=getAllPubNodes();
      if(RotaCarMap.pubView==='google'&&!(RotaCarMap.gmapsReady&&!RotaCarMap.gmapsFailed)){
        setIframeSrcSafe('gmaps-embed-pub', gmapsEmbedRouteURL(n[0].city, n[n.length-1].city, 'm')); return;
      }
      if(RotaCarMap.pubView==='pins'&&RotaCarMap.lPub&&window.L){
        RotaCarMap.lPubLayers.forEach(l=>RotaCarMap.lPub.removeLayer(l)); RotaCarMap.lPubLayers=[];
        if(n.length>=2){RotaCarMap.lPubLayers.push(L.polyline(n.map(x=>[x.lat,x.lng]),{color:'#1A73E8',weight:5}).addTo(RotaCarMap.lPub));RotaCarMap.lPub.fitBounds(L.latLngBounds(n.map(x=>[x.lat,x.lng])),{padding:[24,24]});}
        n.forEach((x,i)=>RotaCarMap.lPubLayers.push(L.circleMarker([x.lat,x.lng],{radius:7,fillColor:i===0?'#000':(i===n.length-1?'#10B981':'#F59E0B'),color:'#FFF',weight:2,fillOpacity:1}).addTo(RotaCarMap.lPub)));
      }
    }
    function initLeafletPub(){if(RotaCarMap.lPub||!window.L)return;RotaCarMap.lPub=L.map('leaflet-pub').setView([-6.36,-36.56],8);L.tileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png').addTo(RotaCarMap.lPub);RotaCarMap.lPub.on('click',e=>{if(pubModel.mapPickerTarget===null)return;const tg=pubModel.mapPickerTarget,pt=tg===0?pubModel.origin:(tg==='dest'?pubModel.dest:pubModel.stops[tg-1]);if(pt){pt.lat=e.latlng.lat;pt.lng=e.latlng.lng;pubModel.mapPickerTarget=null;recalcSegmentsGeometryAndPrices(false);recalcSuggestedTimes(false);renderPublishAll();showToast('Pino ajustado!','success');}});}

    function renderPublishAll(){
      const n=getAllPubNodes(),v=validatePublishRoute();
      document.getElementById('pub-route-method-badge').textContent=pubModel.routeMethod==='osrm'?'Rota rodoviária · OSRM':'Estimativa GPS/Haversine';
      document.getElementById('pub-gmaps-ext').href=gmapsDirURL(n[0],n[n.length-1],n.slice(1,-1));
      document.getElementById('pub-stops-list').innerHTML=pubModel.stops.length?pubModel.stops.map((s,i)=>`<div class="p-3 rounded-xl bg-gray-50 border space-y-2 text-xs"><div class="flex justify-between items-center"><b>Parada ${i+1}</b><div class="flex gap-1"><button type="button" onclick="movePublishStop(${i},-1)" class="px-1.5 bg-white border rounded">↑</button><button type="button" onclick="movePublishStop(${i},1)" class="px-1.5 bg-white border rounded">↓</button><button type="button" onclick="removePublishStop(${i})" class="px-1.5 bg-red-50 text-red-600 border rounded">✕</button></div></div><input list="cities-landmarks-list" value="${s.city}" onchange="onPublishPointLocChange(${i+1},this.value)" class="w-full px-2.5 py-1.5 rounded bg-white border"/><div class="grid grid-cols-2 gap-2"><input id="pub-stop-date-${i}" type="date" value="${s.date}" onchange="onPublishPointTimeEdit(${i+1})" class="px-2 py-1 rounded bg-white border"/><input id="pub-stop-time-${i}" type="time" value="${s.time}" onchange="onPublishPointTimeEdit(${i+1})" class="px-2 py-1 rounded bg-white border"/></div></div>`).join(''):'<div class="text-xs text-gray-400 text-center p-2 border border-dashed rounded-xl">Nenhuma parada intermediária.</div>';
      document.getElementById('pub-dest-badge').classList.toggle('hidden',!pubModel.dest.timeManualOverride);
      document.getElementById('pub-dest-reset-btn').classList.toggle('hidden',!pubModel.dest.timeManualOverride);
      document.getElementById('pub-dest-suggested-hint').textContent=pubModel.dest.sugTime?`Sugerido pela rota: ${pubModel.dest.sugDate} às ${pubModel.dest.sugTime}`:'';
      document.getElementById('pub-validation-box').className=`rounded-xl p-2.5 text-xs font-semibold border ${v.ok?'bg-emerald-50 border-emerald-200 text-emerald-700':'bg-red-50 border-red-200 text-red-700'}`;
      document.getElementById('pub-validation-box').innerHTML=v.ok?'✓ Rota e horários válidos!':'⚠️ '+v.errs[0];
      document.getElementById('pub-validation-box').classList.remove('hidden');
      document.getElementById('pub-segments-preview').innerHTML=pubModel.segments.map((s,i)=>`<div class="p-2.5 rounded-xl bg-gray-50 border flex justify-between items-center text-xs"><div><b>${n[i].city} → ${n[i+1].city}</b><div class="text-[10px] text-gray-500">${s.km} km · ~${fmtDurationMin(s.min)}</div></div><div class="flex items-center gap-1"><button type="button" onclick="stepSegmentPrice(${i},-1)" class="w-6 h-6 bg-white border rounded font-bold">-</button><input type="number" value="${s.price}" onchange="setSegmentPrice(${i},this.value)" class="w-12 px-1 py-1 bg-white border rounded font-bold text-right"/><button type="button" onclick="stepSegmentPrice(${i},1)" class="w-6 h-6 bg-white border rounded font-bold">+</button></div></div>`).join('');
      const km=pubModel.segments.reduce((a,s)=>a+s.km,0),min=pubModel.segments.reduce((a,s)=>a+s.min,0),tot=pubModel.totalPriceManual??pubModel.segments.reduce((a,s)=>a+s.price,0),p=getCalcParams(),fuel=(km/Math.max(1,p.kml))*p.fuel;
      document.getElementById('pub-total-price-input').value=tot;
      document.getElementById('pub-total-reset-btn').classList.toggle('hidden',pubModel.totalPriceManual===null);
      document.getElementById('pub-finance-box').innerHTML=`<div class="flex justify-between"><span>⛽ Combustível:</span><b>${fmtBRL(fuel)}</b></div><div class="flex justify-between"><span>💰 Receita máx (${v.seats||0} vagas):</span><b class="text-emerald-700">${fmtBRL(tot*(v.seats||0))}</b></div>`;
      document.getElementById('pub-summary-strip').innerHTML=`<div class="bg-white rounded-xl p-2.5 border"><div class="text-[10px] text-gray-500 font-bold">DISTÂNCIA</div><div class="font-extrabold">${km} km</div></div><div class="bg-white rounded-xl p-2.5 border"><div class="text-[10px] text-gray-500 font-bold">DURAÇÃO</div><div class="font-extrabold">${fmtDurationMin(min)}</div></div><div class="bg-white rounded-xl p-2.5 border"><div class="text-[10px] text-gray-500 font-bold">VAGAS</div><div class="font-extrabold">${v.seats||'—'}</div></div><div class="bg-white rounded-xl p-2.5 border"><div class="text-[10px] text-gray-500 font-bold">TOTAL</div><div class="font-extrabold text-emerald-600">${fmtBRL(tot)}</div></div><div class="bg-white rounded-xl p-2.5 border"><div class="text-[10px] text-gray-500 font-bold">COMBUST.</div><div class="font-extrabold">${fmtBRL(fuel)}</div></div><div class="bg-white rounded-xl p-2.5 border"><div class="text-[10px] text-gray-500 font-bold">MAPA</div><div class="font-extrabold text-xs text-[#1A73E8]">Google</div></div>`;
      renderPubMap();
    }
    function submitPublishForm(e){
      e.preventDefault();const v=validatePublishRoute();if(!v.ok){showToast(v.errs[0],'red');return;}
      const nodes=v.nodes,veh=state.myVehicles[0],legs=nodes.length-1,prices={};
      for(let i=0;i<nodes.length;i++)for(let j=i+1;j<nodes.length;j++){let s=0;for(let k=i;k<j;k++)s+=pubModel.segments[k].price;prices[`${i}-${j}`]=s;}
      const rideId='ride-'+Date.now();
      const nr={id:rideId,driverName:state.driverProfile.name,acceptParcels:document.getElementById('pub-accept-parcels').checked,acceptMode:document.getElementById('pub-accept-mode').value,vehicle:`${veh.brand} ${veh.model} ${veh.year}`,plate:veh.plate,vehicleData:veh,pix:{...state.driverProfile.pix},totalSeats:v.seats,stops:nodes.map(n=>({city:n.city,date:n.date,time:n.time})),prices,seats:Array.from({length:v.seats},(_,i)=>({id:i+1,segments:Array(legs).fill(null)}))};
      state.rides.unshift(nr);
      state.routeHistory.unshift({id:`PER-${new Date().getFullYear()}-${String(state.routeHistory.length+1).padStart(4,'0')}`,refId:rideId,type:'Publicada',status:'Agendada',driverName:nr.driverName,totalSeats:v.seats,stops:nr.stops,km:pubModel.segments.reduce((a,s)=>a+s.km,0),duration:fmtDurationMin(pubModel.segments.reduce((a,s)=>a+s.min,0)),amount:prices[`0-${legs}`]});
      saveState();renderAll();
      showToastAction('✅ Carona publicada!','Ver no Google Maps',()=>{document.getElementById('search-origin').value='';document.getElementById('search-dest').value='';document.getElementById('search-date').value=nr.stops[0].date;document.getElementById('search-time').value=nr.stops[0].time;switchTab('buscar');setTimeout(()=>{applySearch();selectRide(rideId,true);},120);});
    }

    /*************************************************************************
     * 7. CHECKOUT PIX, VIAGENS, ENCOMENDAS, HISTÓRICO, LEILÃO, CHAT, SEGURANÇA
     *************************************************************************/
    function buildMatrixHTML(r,oi,di,picked){const legs=r.stops.length-1;return `<div class="overflow-x-auto rounded-xl border"><table class="w-full text-[10px] border-collapse"><thead class="bg-gray-100"><tr><th class="p-2 text-left">Vaga</th>${Array.from({length:legs},(_,k)=>`<th class="p-2">${r.stops[k].city.split(' ')[0]}→${r.stops[k+1].city.split(' ')[0]}</th>`).join('')}</tr></thead><tbody>${r.seats.map(s=>`<tr class="${picked===s.id?'bg-blue-50':''}"><td class="p-2 font-bold">A${s.id}</td>${s.segments.map((v,k)=>v===null?`<td class="p-1"><div onclick="checkoutCtx.seatId=${s.id};renderCheckout()" class="h-7 rounded flex items-center justify-center font-bold border ${lastPulseKey===`${r.id}-${s.id}-${k}`?'bg-emerald-500 text-white pulse-free':'bg-emerald-50 text-emerald-700 cursor-pointer'}">Livre</div></td>`:`<td class="p-1"><div class="h-7 rounded flex items-center justify-center font-bold bg-red-500 text-white">OCUP</div></td>`).join('')}</tr>`).join('')}</tbody></table></div>`;}
    function openCheckout(rideId,oi,di,pref=null){const r=state.rides.find(x=>x.id===rideId);if(!r)return;const s=pref?r.seats.find(x=>x.id===pref):getFreeSeats(r,oi,di)[0];checkoutCtx={rideId,oi,di,seatId:s?.id||null,method:'pix',refundPixKey:state.userProfile.pixRefundKey,pickup:r.stops[oi].city,dropoff:r.stops[di].city};renderCheckout();document.getElementById('checkout-modal').classList.remove('hidden');}
    function renderCheckout(){const c=checkoutCtx,r=state.rides.find(x=>x.id===c.rideId);if(!r)return;const price=getPrice(r,c.oi,c.di);document.getElementById('ck-title').textContent=`${r.stops[c.oi].city} → ${r.stops[c.di].city}`;document.getElementById('ck-sub').textContent=`${r.driverName} · ${r.vehicle}`;document.getElementById('ck-body').innerHTML=`${buildMatrixHTML(r,c.oi,c.di,c.seatId)}<div class="grid grid-cols-2 gap-2 text-xs"><input value="${c.pickup}" oninput="checkoutCtx.pickup=this.value" placeholder="Local embarque" class="px-2.5 py-2 rounded-xl bg-gray-100"/><input value="${c.dropoff}" oninput="checkoutCtx.dropoff=this.value" placeholder="Local desembarque" class="px-2.5 py-2 rounded-xl bg-gray-100"/></div><div class="grid grid-cols-2 gap-2 text-xs font-bold"><button type="button" onclick="checkoutCtx.method='pix';renderCheckout()" class="p-2.5 rounded-xl border ${c.method==='pix'?'bg-black text-white':'bg-gray-100'}">⚡ Pix Direto</button><button type="button" onclick="checkoutCtx.method='driver';renderCheckout()" class="p-2.5 rounded-xl border ${c.method==='driver'?'bg-black text-white':'bg-gray-100'}">💵 Ao Motorista</button></div>${c.method==='pix'?`<div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3 flex items-center gap-3">${generateQRSVG(r.pix.key,96)}<div class="text-xs flex-1"><b>${r.pix.holder} (${r.pix.bank})</b><div class="font-mono text-[11px]">${r.pix.key}</div><input value="${c.refundPixKey}" oninput="checkoutCtx.refundPixKey=this.value" placeholder="Sua chave Pix p/ estorno" class="mt-1 w-full px-2 py-1 rounded bg-white border text-[11px] font-mono"/></div></div>`:''}<button onclick="confirmCheckout()" class="w-full py-3.5 rounded-xl bg-black text-white text-sm font-bold">Confirmar (${fmtBRL(price)})</button>`;}
    function confirmCheckout(){const c=checkoutCtx,r=state.rides.find(x=>x.id===c.rideId),s=r?.seats.find(x=>x.id===c.seatId);if(!r||!s)return;const bkId='bk-'+Date.now(),txnId='RC-'+Math.floor(100000+Math.random()*899999),price=getPrice(r,c.oi,c.di);for(let k=c.oi;k<c.di;k++)s.segments[k]=bkId;state.bookings.push({id:bkId,rideId:r.id,seatId:s.id,originIdx:c.oi,destIdx:c.di,passengerName:state.userProfile.name,price,pin:r.acceptMode==='auto'?genPIN():null,pickup:c.pickup,dropoff:c.dropoff,status:r.acceptMode==='auto'?'confirmada':'pendente',payMethod:c.method,payStatus:r.acceptMode==='auto'?'Pix Confirmado':'Pix Pago — Em análise',txnId,refundPixKey:c.refundPixKey});state.transactions.unshift({id:txnId,route:`${r.stops[c.oi].city} → ${r.stops[c.di].city}`,method:c.method==='pix'?'Pix Direto':'Ao motorista',amount:price,status:r.acceptMode==='auto'?'Pix Confirmado':'Pix Pago — Em análise',bookingId:bkId,date:todayStr()});if(r.id==='ride-1'&&c.oi===1&&c.di===2&&s.id===3)lastPulseKey='ride-1-3-0';saveState();closeModal('checkout-modal');renderAll();showToastAction('✅ Reserva registrada!','Ver em Viagens',()=>switchTab('viagens'));}

    function approveBooking(id){const b=state.bookings.find(x=>x.id===id);if(!b)return;b.status='confirmada';b.pin=genPIN();b.payStatus='Pix Confirmado';const t=state.transactions.find(x=>x.bookingId===id);if(t)t.status='Pix Confirmado';state.notifications.unshift({id:'n-'+Date.now(),title:'Reserva Confirmada!',body:`PIN ${b.pin} liberado nos canais: App, WhatsApp e E-mail.`,time:'Agora',unread:true});saveState();renderAll();showToast('Reserva aprovada e usuário notificado!','success');}
    function openRefuseModal(id){refuseBookingId=id;const b=state.bookings.find(x=>x.id===id);document.getElementById('refuse-body').innerHTML=`<form onsubmit="confirmRefuseWithRefund(event)" class="space-y-3 text-xs"><p>Estorno obrigatório imediato de <b>${fmtBRL(b.price)}</b> para <b>${b.refundPixKey}</b>.</p><input id="ref-e2e" required value="${genE2E('D')}" class="w-full p-2 rounded-xl bg-gray-100 font-mono"/><label class="flex gap-2 p-2 rounded-xl bg-red-50 border border-red-200"><input type="checkbox" required/>Confirmo que realizei o estorno integral do Pix imediatamente.</label><button class="w-full py-2.5 rounded-xl bg-red-600 text-white font-bold">Recusar &amp; Estornar Pix</button></form>`;document.getElementById('refuse-modal').classList.remove('hidden');}
    function confirmRefuseWithRefund(e){e.preventDefault();const b=state.bookings.find(x=>x.id===refuseBookingId);if(!b)return;const r=state.rides.find(x=>x.id===b.rideId),s=r?.seats.find(x=>x.id===b.seatId);if(s){for(let k=b.originIdx;k<b.destIdx;k++)if(s.segments[k]===b.id)s.segments[k]=null;}b.status='recusada';b.payStatus='Pix Estornado';const t=state.transactions.find(x=>x.bookingId===b.id);if(t)t.status='Pix Estornado';state.notifications.unshift({id:'n-'+Date.now(),title:'Reserva Recusada — Pix Estornado',body:`ID E2E: ${document.getElementById('ref-e2e').value}.`,time:'Agora',unread:true});saveState();closeModal('refuse-modal');renderAll();showToast('Pix estornado e trecho liberado!','success');}

    function setTripsRole(r){tripsRole=r;document.getElementById('trips-role-pax').className=`px-4 py-1.5 rounded-full text-xs font-bold ${r==='passenger'?'bg-black text-white':'text-gray-600'}`;document.getElementById('trips-role-drv').className=`px-4 py-1.5 rounded-full text-xs font-bold flex items-center gap-1 ${r==='driver'?'bg-black text-white':'text-gray-600'}`;renderTrips();}
    function renderTrips(){
      const active=state.bookings.find(b=>b.status==='confirmada'||b.status==='pendente')||state.bookings[0];
      const ar=active?state.rides.find(x=>x.id===active.rideId):state.rides[0];
      const o=active?.pickup||ar?.stops[0]?.city||'Caicó',d=active?.dropoff||ar?.stops[ar.stops.length-1]?.city||'Currais Novos';
      setIframeSrcSafe('gmaps-embed-trips', gmapsEmbedRouteURL(o,d,'m'));
      document.getElementById('trips-gmaps-ext').href=gmapsDirURL(o,d);
      document.getElementById('trips-map-label').textContent=`🗺️ Acompanhando: ${o} → ${d} (Google Maps)`;
      const pax=tripsRole==='passenger';
      document.getElementById('trips-pax-view').classList.toggle('hidden',!pax);
      document.getElementById('trips-drv-view').classList.toggle('hidden',pax);
      document.getElementById('trips-pax-view').innerHTML=state.bookings.slice().reverse().map(b=>{const r=state.rides.find(x=>x.id===b.rideId);return `<div class="bg-white rounded-2xl p-4 border flex flex-wrap justify-between items-center gap-2 text-xs"><div><b>${r?.stops[b.originIdx]?.city} → ${r?.stops[b.destIdx]?.city}</b> · ${b.status.toUpperCase()}<div>${b.payStatus} · ${fmtBRL(b.price)} ${b.pin?`· PIN <b>${b.pin}</b>`:''}</div></div><div class="flex gap-1.5">${b.status==='confirmada'?`<button onclick="completeTripNow('${b.id}')" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-white font-bold">Concluir &amp; Avaliar</button>`:''}</div></div>`;}).join('');
      const pend=state.bookings.filter(b=>b.status==='pendente');
      document.getElementById('trips-drv-view').innerHTML=pend.length?pend.map(b=>`<div class="bg-white rounded-2xl p-4 border-2 border-amber-400 space-y-2 text-xs"><div><b>${b.passengerName} · ${fmtBRL(b.price)}</b> (${b.pickup} → ${b.dropoff})</div><div class="flex gap-2"><button onclick="approveBooking('${b.id}')" class="flex-1 py-2 rounded-xl bg-emerald-500 text-white font-bold">Confirmar Pix &amp; Aprovar</button><button onclick="openRefuseModal('${b.id}')" class="flex-1 py-2 rounded-xl bg-red-500 text-white font-bold">Recusar &amp; Estornar Pix</button></div></div>`).join(''):'<div class="bg-white p-6 rounded-2xl border text-center text-xs text-gray-500">Sem solicitações pendentes.</div>';
    }
    function completeTripNow(id){const b=state.bookings.find(x=>x.id===id);if(b){b.status='concluida';saveState();renderTrips();openReviewModal(id);}}
    function openReviewModal(id){const b=state.bookings.find(x=>x.id===id),r=state.rides.find(x=>x.id===b?.rideId);reviewCtx={driverName:r.driverName,stars:5};document.getElementById('rev-title').textContent=`Avaliar ${r.driverName}`;document.getElementById('rev-body').innerHTML=`<div class="flex justify-center gap-2 text-3xl">${[1,2,3,4,5].map(n=>`<button onclick="reviewCtx.stars=${n}" class="text-amber-400">★</button>`).join('')}</div><textarea id="rv-text" rows="2" placeholder="Comentário..." class="w-full p-2 rounded-xl bg-gray-100 text-xs"></textarea><button onclick="submitReview()" class="w-full py-2.5 rounded-xl bg-black text-white text-xs font-bold">Enviar avaliação</button>`;document.getElementById('review-modal').classList.remove('hidden');}
    function submitReview(){const d=reviewCtx.driverName;if(!state.reviewsByDriver[d])state.reviewsByDriver[d]=[];state.reviewsByDriver[d].push({stars:reviewCtx.stars,text:document.getElementById('rv-text').value});const ai=analyzeDriver(d);saveState();closeModal('review-modal');renderAll();showToast(`Avaliação salva! Nova nota de ${d}: ★ ${ai.rating.toFixed(2)}`,'success');}

    function createAuction(e){e.preventDefault();state.auctions.unshift({id:'auc-'+Date.now(),origin:document.getElementById('auc-origin').value,dest:document.getElementById('auc-dest').value,maxPrice:Number(document.getElementById('auc-max').value),bids:[]});saveState();renderAuctions();showToast('Leilão publicado!','success');}
    function simulateBid(id){const a=state.auctions.find(x=>x.id===id);if(a){a.bids.push({driverName:'Carlos Medeiros',amount:Math.max(8,(a.bids[a.bids.length-1]?.amount||a.maxPrice)-1)});saveState();renderAuctions();}}
    function renderAuctions(){document.getElementById('auction-list').innerHTML=state.auctions.map(a=>`<div class="bg-white rounded-2xl p-4 border space-y-2 text-xs"><div class="flex justify-between font-extrabold"><span>${a.origin} → ${a.dest}</span><span>Teto ${fmtBRL(a.maxPrice)}</span></div><div class="text-gray-500">${a.bids.length?`Menor lance: <b>${fmtBRL(Math.min(...a.bids.map(b=>b.amount)))}</b>`:'Aguardando lances...'}</div><div class="flex gap-2"><button onclick="simulateBid('${a.id}')" class="px-3 py-1 rounded bg-gray-100 font-bold">Simular lance</button><a href="${gmapsDirURL(a.origin,a.dest)}" target="_blank" rel="noopener" class="px-3 py-1 rounded bg-blue-50 text-[#1A73E8] border border-blue-200 font-bold">Google Maps ↗</a></div></div>`).join('');}

    function renderParcelsFormAndList(){const sel=document.getElementById('par-ride-id');if(sel)sel.innerHTML=state.rides.filter(r=>r.acceptParcels).map(r=>`<option value="${r.id}">${r.driverName} · ${r.stops[0].city}→${r.stops[r.stops.length-1].city}</option>`).join('');const o=document.getElementById('par-origin'),d=document.getElementById('par-dest');if(o&&!o.options.length){CITY_NAMES.forEach(c=>{o.add(new Option(c,c));d.add(new Option(c,c));});o.value='Caicó';d.value='Currais Novos';}renderParcelDriverPixPreview();updateParcelMap();renderParcels();}
    function updateParcelMap(){const o=document.getElementById('par-origin')?.value||'Caicó',d=document.getElementById('par-dest')?.value||'Currais Novos';setIframeSrcSafe('gmaps-embed-parcel',gmapsEmbedRouteURL(o,d,'m'));const a=document.getElementById('par-gmaps-ext');if(a)a.href=gmapsDirURL(o,d);}
    function renderParcelDriverPixPreview(){const r=state.rides.find(x=>x.id===document.getElementById('par-ride-id')?.value);document.getElementById('par-driver-pix-box').innerHTML=r?.pix?`<div class="p-2 rounded-xl bg-emerald-50 border border-emerald-200 text-xs">Pix do motorista: <b>${r.pix.holder}</b> (${r.pix.bank})</div>`:'';}
    function updateParcelPriceUI(){const sz=document.querySelector('input[name="par-size"]:checked')?.value||'P';document.getElementById('par-price-display').textContent=fmtBRL({P:15,M:25,G:35}[sz]);}
    function createParcel(e){e.preventDefault();const code='RC-'+Math.floor(100000+Math.random()*899999);state.parcels.unshift({code,origin:document.getElementById('par-origin').value,dest:document.getElementById('par-dest').value,desc:document.getElementById('par-desc').value,status:'Em análise Pix',pin:genPIN()});saveState();renderParcels();showToast(`Encomenda ${code} registrada!`,'success');}
    function renderParcels(){const q=(document.getElementById('par-track-search')?.value||'').trim().toUpperCase();document.getElementById('parcel-list').innerHTML=state.parcels.filter(p=>!q||p.code.includes(q)).map(p=>`<div class="bg-white rounded-2xl p-4 border flex justify-between items-center text-xs"><div><b class="font-mono">${p.code}</b> · ${p.origin} → ${p.dest}<div class="text-gray-500">${p.desc} · PIN: ${p.pin}</div></div><span class="font-bold text-[#1A73E8]">${p.status}</span></div>`).join('');}

    function renderHistory(){
      const q=normTxt(document.getElementById('hist-search')?.value||''),tf=document.getElementById('hist-type-filter')?.value||'all';
      const list=state.routeHistory.filter(h=>(tf==='all'||h.type===tf)&&(!q||normTxt(h.id+h.driverName+h.stops.map(s=>s.city).join(' ')).includes(q)));
      document.getElementById('hist-kpis').innerHTML=`<div class="bg-white p-4 rounded-2xl border"><div class="text-[10px] font-bold text-gray-500">PERCURSOS</div><div class="text-2xl font-extrabold">${state.routeHistory.length}</div></div>`;
      document.getElementById('hist-list').innerHTML=list.map(h=>`<div class="bg-white rounded-2xl p-4 border flex flex-wrap justify-between items-center gap-2 text-xs"><div><b class="font-mono">${h.id}</b> · ${h.type}<div>${h.stops.map(s=>s.city).join(' → ')}</div></div><div class="flex items-center gap-2"><b class="text-emerald-600">${fmtBRL(h.amount)}</b><button onclick="openHistDetail('${h.id}')" class="px-2.5 py-1 rounded-lg bg-blue-50 text-[#1A73E8] border border-blue-200 font-bold">Ver mapa</button></div></div>`).join('');
    }
    function openHistDetail(id){const h=state.routeHistory.find(x=>x.id===id);if(!h)return;const o=h.stops[0].city,d=h.stops[h.stops.length-1].city;document.getElementById('hdm-title').textContent=`${h.id} · ${o} → ${d}`;setIframeSrcSafe('gmaps-embed-hist',gmapsEmbedRouteURL(o,d,'m'));document.getElementById('hdm-body').innerHTML=`<div><b>Motorista:</b> ${h.driverName} · <b>Distância:</b> ${h.km} km · <b>Valor:</b> ${fmtBRL(h.amount)}</div>`;document.getElementById('hist-detail-modal').classList.remove('hidden');}
    function exportHistoryJSON(){const s=JSON.stringify(state.routeHistory,null,2);triggerDownloadRobust('rotacar-historico.json',s,'application/json',()=>openGenericExportModal('rotacar-historico.json',s,'application/json'));}
    function exportHistoryCSV(){const s=['id,tipo,status,motorista,valor'].concat(state.routeHistory.map(h=>[h.id,h.type,h.status,`"${h.driverName}"`,h.amount].join(','))).join('\n');triggerDownloadRobust('rotacar-historico.csv',s,'text/csv;charset=utf-8',()=>openGenericExportModal('rotacar-historico.csv',s,'text/csv;charset=utf-8'));}

    function renderPayments(){
      const paid=state.transactions.filter(t=>t.status.includes('Confirmado')).reduce((s,t)=>s+t.amount,0),pend=state.transactions.filter(t=>t.status.includes('análise')).reduce((s,t)=>s+t.amount,0),ref=state.transactions.filter(t=>t.status.includes('Estornado')).reduce((s,t)=>s+t.amount,0);
      document.getElementById('payments-summary-grid').innerHTML=`<div class="bg-white p-4 rounded-2xl border"><div class="text-[10px] font-bold text-gray-500">PAGO VIA PIX</div><div class="text-2xl font-extrabold text-emerald-600">${fmtBRL(paid)}</div></div><div class="bg-white p-4 rounded-2xl border"><div class="text-[10px] font-bold text-gray-500">AGUARDANDO</div><div class="text-2xl font-extrabold text-amber-500">${fmtBRL(pend)}</div></div><div class="bg-white p-4 rounded-2xl border"><div class="text-[10px] font-bold text-gray-500">ESTORNADO</div><div class="text-2xl font-extrabold text-red-500">${fmtBRL(ref)}</div></div>`;
      document.getElementById('payments-txns-body').innerHTML=state.transactions.filter(t=>payFilter==='all'||(payFilter==='confirmado'&&t.status.includes('Confirmado'))||(payFilter==='analise'&&t.status.includes('análise'))||(payFilter==='estornado'&&t.status.includes('Estornado'))).map(t=>`<tr><td class="px-4 py-2 font-bold">${t.route}</td><td class="px-4 py-2">${t.status}</td><td class="px-4 py-2 text-right font-extrabold">${fmtBRL(t.amount)}</td><td class="px-4 py-2 text-right"><button onclick="printReceipt('${t.id}')" class="px-2 py-1 bg-gray-100 rounded font-bold">Imprimir</button></td></tr>`).join('');
    }
    function printReceipt(id){const t=state.transactions.find(x=>x.id===id);if(!t)return;document.getElementById('print-area').innerHTML=`<div style="max-width:420px;margin:0 auto;border:2px solid #000;padding:20px;border-radius:12px;">${getPrintLogoHTML()}<h3>Comprovante ${t.id}</h3><p>${t.route} · <b>${fmtBRL(t.amount)}</b></p><p>Status: ${t.status}</p></div>`;window.print();}

    function renderDriverCenter(){const p=state.driverProfile.pix;document.getElementById('driver-overview').innerHTML=`<div class="bg-white rounded-2xl p-5 border flex flex-wrap justify-between items-center gap-3 text-xs"><div><b class="text-base">Pix do Motorista</b><div class="font-mono font-bold text-emerald-700">${p.key}</div><div>${p.holder} · ${p.bank}</div></div><button onclick="openDriverWizard(5)" class="px-4 py-2 rounded-xl bg-black text-white font-bold">Editar Pix / Veículo</button></div>`;}
    function openDriverWizard(step=1){driverWizStep=step;driverWizDraft={pix:{...state.driverProfile.pix},vehicle:{...state.myVehicles[0]}};document.getElementById('driver-wizard-wrap').classList.remove('hidden');renderWizardStep();}
    function closeDriverWizard(){document.getElementById('driver-wizard-wrap').classList.add('hidden');}
    function fillWizardDemo(){driverWizDraft.pix={acceptsPix:true,type:'phone',key:'(84) 99912-3456',holder:'João Silva',bank:'Nubank'};renderWizardStep();}
    function renderWizardStep(){document.getElementById('wiz-stepper').innerHTML=['1. Motorista','2. Veículo','3. Caract.','4. Fotos','5. Pix'].map((l,i)=>`<button type="button" onclick="driverWizStep=${i+1};renderWizardStep()" class="py-1.5 rounded-xl text-[11px] font-bold border ${i+1===driverWizStep?'bg-black text-white':'bg-gray-100'}">${l}</button>`).join('');document.getElementById('wiz-next-btn').classList.toggle('hidden',driverWizStep===5);document.getElementById('wiz-submit-btn').classList.toggle('hidden',driverWizStep!==5);document.getElementById('wiz-content').innerHTML=driverWizStep===5?`<div class="space-y-2 text-xs"><label class="font-bold">Chave Pix do Motorista</label><input value="${driverWizDraft.pix.key||''}" oninput="driverWizDraft.pix.key=this.value" class="w-full p-2.5 rounded-xl bg-gray-100 font-mono"/></div>`:`<div class="p-4 rounded-xl bg-gray-100 text-xs">Etapa ${driverWizStep} (${driverWizDraft.vehicle.brand} ${driverWizDraft.vehicle.model}).</div>`;}
    function wizardStep(d){driverWizStep=Math.max(1,Math.min(5,driverWizStep+d));renderWizardStep();}
    function submitDriverWizard(){state.driverProfile.pix={...driverWizDraft.pix,acceptsPix:true};saveState();closeDriverWizard();renderAll();showToast('Cadastro e Pix salvos!','success');}

    function openGPSDrawer(){document.getElementById('chat-gps-drawer').classList.toggle('hidden');}
    function openNegotiateDrawer(){document.getElementById('chat-neg-drawer').classList.toggle('hidden');}
    function sendActiveChatMsg(e){e.preventDefault();const el=document.getElementById('chat-active-input');if(!el.value.trim())return;const t=state.chats.find(x=>x.id===activeThreadId)||state.chats[0];t.messages.push({sender:'me',type:'text',text:el.value.trim()});el.value='';saveState();renderChatView();}
    function sendChatGPSPreset(l,lat,lng){const t=state.chats.find(x=>x.id===activeThreadId)||state.chats[0];t.messages.push({sender:'me',type:'gps',label:l,lat,lng});saveState();renderChatView();}
    function sendChatProposal(){const t=state.chats.find(x=>x.id===activeThreadId)||state.chats[0];t.messages.push({sender:'me',type:'text',text:`🤝 Proposta: ${document.getElementById('neg-subject').value} — ${fmtBRL(document.getElementById('neg-amount').value)}`});saveState();renderChatView();}
    function sendMyPixInChat(){const t=state.chats.find(x=>x.id===activeThreadId)||state.chats[0];t.messages.push({sender:'me',type:'text',text:`⚡ Pix: ${state.driverProfile.pix.key}`});saveState();renderChatView();}
    function renderChatView(){if(!activeThreadId&&state.chats[0])activeThreadId=state.chats[0].id;const t=state.chats.find(x=>x.id===activeThreadId)||state.chats[0];if(!t)return;t.unread=0;updateBadges();document.getElementById('chat-threads-list').innerHTML=state.chats.map(x=>`<button onclick="activeThreadId='${x.id}';renderChatView()" class="w-full p-3 text-left text-xs font-bold ${x.id===activeThreadId?'bg-gray-100':''}">${x.title}</button>`).join('');document.getElementById('chat-active-name').textContent=t.driverName;document.getElementById('chat-active-messages').innerHTML=t.messages.map(m=>m.type==='gps'?`<div class="flex ${m.sender==='me'?'justify-end':''}"><div class="p-3 rounded-2xl text-xs bg-white border border-blue-200 shadow-sm space-y-1"><b>📍 ${m.label}</b><a href="${gmapsSearchURL(m.lat,m.lng)}" target="_blank" rel="noopener" class="block text-[#1A73E8] font-bold hover:underline">Abrir no Google Maps ↗</a></div></div>`:`<div class="flex ${m.sender==='me'?'justify-end':''}"><div class="px-3 py-2 rounded-2xl text-xs ${m.sender==='me'?'bg-black text-white':'bg-white border'}">${m.text}</div></div>`).join('');}

    function openUserProfileModal(){const u=state.userProfile;document.getElementById('user-profile-body').innerHTML=`<form onsubmit="saveUserProfile(event)" class="space-y-3 text-xs"><input id="up-name" required value="${u.name}" class="w-full p-2.5 rounded-xl bg-gray-100"/><input id="up-wa" required value="${u.whatsapp}" class="w-full p-2.5 rounded-xl bg-gray-100 font-mono"/><input id="up-email" required value="${u.email}" class="w-full p-2.5 rounded-xl bg-gray-100"/><input id="up-pix" required value="${u.pixRefundKey}" class="w-full p-2.5 rounded-xl bg-emerald-50 border border-emerald-200 font-mono"/><button class="w-full py-2.5 rounded-xl bg-black text-white font-bold">Salvar Cadastro</button></form>`;document.getElementById('user-profile-modal').classList.remove('hidden');}
    function saveUserProfile(e){e.preventDefault();state.userProfile.name=document.getElementById('up-name').value;state.userProfile.whatsapp=document.getElementById('up-wa').value;state.userProfile.email=document.getElementById('up-email').value;state.userProfile.pixRefundKey=document.getElementById('up-pix').value;saveState();closeModal('user-profile-modal');showToast('Cadastro salvo!','success');}
    function openNotificationsModal(){state.notifications.forEach(n=>n.unread=false);saveState();updateBadges();document.getElementById('notifications-body').innerHTML=state.notifications.map(n=>`<div class="bg-white p-3 rounded-xl border text-xs"><b>${n.title}</b><div class="text-gray-600">${n.body}</div></div>`).join('');document.getElementById('notifications-modal').classList.remove('hidden');}

    function togglePolicyAccept(v){state.policyAccepted=v;saveState();renderSecurityTab();}
    function renderSecurityTab(){const q=normTxt(document.getElementById('sec-search')?.value||'');document.getElementById('sec-policy-accept').checked=!!state.policyAccepted;document.getElementById('sec-policy-status').innerHTML=state.policyAccepted?'<span class="text-emerald-600 font-bold">✓ Aceita</span>':'<span class="text-amber-600 font-bold">Pendente</span>';document.getElementById('sec-sections-list').innerHTML=POLICY_SECTIONS.filter(s=>!q||normTxt(s.title+s.body).includes(q)).map(s=>`<div class="bg-white rounded-2xl p-4 border"><b class="text-xs">${s.title}</b><p class="text-[11px] text-gray-600 mt-1">${s.body}</p></div>`).join('');document.getElementById('sec-contacts-list').innerHTML=state.trustedContacts.map(c=>`<div class="flex justify-between p-2 rounded bg-gray-100 text-xs"><b>${c.name} (${c.rel})</b><a href="https://wa.me/${c.phone}" target="_blank" class="text-emerald-700 font-bold">WhatsApp</a></div>`).join('');document.getElementById('sec-reports-list').innerHTML=state.reports.map(r=>`<div class="p-2 rounded bg-gray-100 text-[11px]"><b>${r.proto}</b> · ${r.type}</div>`).join('');}
    function addTrustedContact(e){e.preventDefault();state.trustedContacts.push({name:document.getElementById('tc-name').value,rel:document.getElementById('tc-rel').value,phone:document.getElementById('tc-phone').value.replace(/\D/g,'')});e.target.reset();saveState();renderSecurityTab();}
    function submitIncidentReport(e){e.preventDefault();const p='SEG-'+Math.floor(100000+Math.random()*899999);state.reports.unshift({proto:p,type:document.getElementById('rep-type').value});e.target.reset();saveState();renderSecurityTab();showToast(`Protocolo: ${p}`,'info');}
    function printSafetyPolicy(){document.getElementById('print-area').innerHTML=`<div>${getPrintLogoHTML()}<h1>Política de Segurança RotaCar v2.1</h1>${POLICY_SECTIONS.map(s=>`<h3>${s.title}</h3><p>${s.body}</p>`).join('')}</div>`;window.print();}
    function openSOSModal(){document.getElementById('sos-alert-text').value='ALERTA SOS ROTACAR! Preciso de ajuda imediata.';document.getElementById('sos-modal').classList.remove('hidden');let sec=3;document.getElementById('sos-timer').textContent=sec;clearInterval(sosInterval);sosInterval=setInterval(()=>{sec--;document.getElementById('sos-timer').textContent=sec>0?sec:'ATIVO';if(sec<=0)clearInterval(sosInterval);},1000);}
    function cancelSOSCountdown(){clearInterval(sosInterval);document.getElementById('sos-timer').textContent='CANCELADO';}
    function closeSOSModal(){clearInterval(sosInterval);closeModal('sos-modal');}

    function toggleDesktopMore(e){e.stopPropagation();document.getElementById('desktop-more-menu').classList.toggle('hidden');}
    function closeDesktopMore(){document.getElementById('desktop-more-menu')?.classList.add('hidden');}
    document.addEventListener('click',()=>closeDesktopMore());
    function fillGPSInto(id){const el=document.getElementById(id);if(el)el.value='Ponta Negra, Natal';}
    function closeModal(id){document.getElementById(id)?.classList.add('hidden');}
    function updateBadges(){const p=state.bookings.filter(b=>b.status==='pendente').length;['badge-viagens','badge-motorista','badge-trips-drv-pending'].forEach(i=>{const el=document.getElementById(i);if(el){el.textContent=p;el.classList.toggle('hidden',p===0);}});const bh=document.getElementById('badge-historico');if(bh)bh.textContent=state.routeHistory.length;const nu=state.notifications.filter(n=>n.unread).length,bn=document.getElementById('badge-notif');if(bn){bn.textContent=nu;bn.classList.toggle('hidden',nu===0);}const cu=state.chats.reduce((a,t)=>a+(t.unread||0),0),bc=document.getElementById('badge-chat');if(bc){bc.textContent=cu;bc.classList.toggle('hidden',cu===0);}}
    function switchTab(tab){state.currentTab=tab;document.querySelectorAll('.tab-panel').forEach(p=>p.classList.add('hidden'));document.getElementById('tab-'+tab)?.classList.remove('hidden');document.querySelectorAll('.nav-btn').forEach(b=>{const on=b.dataset.tab===tab;b.className=`nav-btn px-3 py-1.5 rounded-full text-xs font-semibold transition flex items-center gap-1 ${on?'bg-black text-white':'text-gray-600 hover:bg-gray-100'}`;});document.querySelectorAll('.mnav-btn').forEach(b=>{b.style.color=b.dataset.tab===tab?'#000':'#6B7280';});if(tab==='buscar')applySearch();if(tab==='publicar')renderPublishAll();if(tab==='leilao')renderAuctions();if(tab==='encomendas')renderParcelsFormAndList();if(tab==='viagens')renderTrips();if(tab==='chat')renderChatView();if(tab==='historico')renderHistory();if(tab==='pagamentos')renderPayments();if(tab==='motorista')renderDriverCenter();if(tab==='seguranca')renderSecurityTab();saveState();}
    function showToast(msg,type='info'){const col={success:'#10B981',red:'#EF4444',info:'#1A73E8'}[type]||'#1A73E8';const el=document.createElement('div');el.className='toast-item bg-black text-white px-4 py-3 rounded-xl shadow-2xl text-xs font-semibold';el.style.borderLeft=`4px solid ${col}`;el.textContent=msg;document.getElementById('toast-container').appendChild(el);setTimeout(()=>{el.style.opacity='0';setTimeout(()=>el.remove(),250);},4500);}
    function showToastAction(msg,btnText,onAction){const el=document.createElement('div');el.className='toast-item bg-black text-white px-4 py-3 rounded-xl shadow-2xl text-xs space-y-2';el.style.borderLeft='4px solid #10B981';el.innerHTML=`<div class="font-semibold">${msg}</div>`;const b=document.createElement('button');b.className='px-3 py-1 rounded-lg bg-emerald-500 text-white font-bold text-[11px]';b.textContent=btnText;b.onclick=()=>{onAction();el.remove();};el.appendChild(b);document.getElementById('toast-container').appendChild(el);setTimeout(()=>{el.style.opacity='0';setTimeout(()=>el.remove(),250);},7000);}
    function renderAll(){updateBadges();applySearch();renderPublishAll();renderAuctions();renderParcelsFormAndList();renderTrips();renderHistory();renderPayments();renderDriverCenter();renderChatView();renderSecurityTab();}

    document.addEventListener('DOMContentLoaded', async () => {
      state = loadState();
      document.getElementById('cities-list').innerHTML = CITY_NAMES.map(c=>`<option value="${c}">`).join('');
      document.getElementById('landmarks-list').innerHTML = LANDMARKS.map(l=>`<option value="${l}">`).join('');
      document.getElementById('cities-landmarks-list').innerHTML = [...CITY_NAMES,...LANDMARKS].map(l=>`<option value="${l}">`).join('');
      initSearchTimeToNow();
      loadPublishPreset('serido');

      const key = RotaCarMap.getApiKey();
      if (key) RotaCarMap.loadGoogleMapsJS(key);

      RotaCarMap.syncHomeLayers();
      RotaCarMap.syncPubLayers();
      switchTab(state.currentTab || 'buscar');
      renderAll();
    });
  </script>
</body>
</html>
