<!DOCTYPE html>
<html lang="zh-TW"><head><script data-bard-client-injected="true">(function(firebaseConfig, initialAuthToken, appId) {
        window.__firebase_config = firebaseConfig;
        window.__initial_auth_token = initialAuthToken;
        window.__app_id = appId;
            })("\n{\n  \"apiKey\": \"AIzaSyCqyCcs2R2e7AegGjvFAwG98wlamtbHvZY\",\n  \"authDomain\": \"bard-frontend.firebaseapp.com\",\n  \"projectId\": \"bard-frontend\",\n  \"storageBucket\": \"bard-frontend.firebasestorage.app\",\n  \"messagingSenderId\": \"175205271074\",\n  \"appId\": \"1:175205271074:web:2b7bd4d34d33bf38e6ec7b\"\n}\n","eyJhbGciOiJSUzI1NiIsImtpZCI6ImU1MzJlZTE3NDhmMzVlYzA5NDhjNzI4ODgzMWYwYjZmZTU3OThhZWIiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJmaXJlYmFzZS1hZG1pbnNkay1mYnN2Y0BiYXJkLWZyb250ZW5kLmlhbS5nc2VydmljZWFjY291bnQuY29tIiwiYXVkIjoiaHR0cHM6Ly9pZGVudGl0eXRvb2xraXQuZ29vZ2xlYXBpcy5jb20vZ29vZ2xlLmlkZW50aXR5LmlkZW50aXR5dG9vbGtpdC52MS5JZGVudGl0eVRvb2xraXQiLCJ1aWQiOiIwNzIwODAwOTY5NzgxMTU4OTUzNCIsImlzcyI6ImZpcmViYXNlLWFkbWluc2RrLWZic3ZjQGJhcmQtZnJvbnRlbmQuaWFtLmdzZXJ2aWNlYWNjb3VudC5jb20iLCJjbGFpbXMiOnsiYXBwSWQiOiJjX2QxYzY5MjlhOGJjMTVjMzFfYWlfc2VuaW9yX2dhbWVfaHViLmh0bWwtODU3In0sImV4cCI6MTc5NzIzNjk2OSwiaWF0IjoxNzk3MjMzMzY5LCJhbGciOiJSUzI1NiJ9.PzMOISGVhngz08QxGBEXy2FyrxXmOZWjZLB2x1Hw39NA5Uk3O7E65DlWxoTSQWA3B6aTJlyNcmvnj4YEt0NOP33RSHXnhoquZCjdhD3P5wKNCWcVHx6dmrzv97jwbXo0kag7k46lljuWi7GbmilkXUvvS4HWAiE_Pgk2HPBSqkUuVN9YFgBQkn1gfa_1ufvl1lA4Z8VzXrGdT1fw8Gfa-NUKK4BfjPp8EzdGYB8Ki9vRqybc5-4OH2xSeV2IAgqxUXcS04jPZ-Oc71r6Ppx9Bg7t5WPggOs7gjsOjVE3qf-drwHy4iswmRpUdXNTIZQNAv38n4FsGCXRMCuxp4wU7A","c_d1c6929a8bc15c31_ai_senior_game_hub.html-857")</script><script data-bard-client-injected="true">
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
</script><script data-bard-client-injected="true">(function() {
  const SCROLL_KEYS = new Set([
    'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight',
    ' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End',
  ]);
  const HORIZONTAL_KEYS = new Set(['ArrowLeft', 'ArrowRight']);

  function isTextEntryTarget(target) {
    if (!target) return false;
    const tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
        tagName === 'SELECT' || target.isContentEditable === true;
  }

  // An element absorbs the key only if it both overflows on the axis being
  // scrolled and is configured to scroll on that axis. The cheap dimension
  // test runs first because getComputedStyle forces a style recalc, and this
  // runs on every keypress. Each axis is read from its own longhand: the
  // 'overflow' shorthand serializes as two values when the axes differ, which
  // is the common 'overflow-x: hidden; overflow-y: auto' pane.
  function canScroll(node, horizontal) {
    const overflows = horizontal ? node.scrollWidth > node.clientWidth
                                 : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    const style = window.getComputedStyle(node);
    const overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  // Walks up from the event target so nested scrollers keep their behavior.
  // <body> is included because pages that pin the root height make it the
  // scroll container.
  function hasScrollableAncestor(target, horizontal) {
    let node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    const scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    // Tolerate a pixel of rounding so subpixel layouts do not look scrollable.
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS.has(event.key)) return;
    if (event.defaultPrevented) return;
    // Alt and Meta turn arrows into browser history navigation, and Ctrl is
    // reserved for shortcuts, so none of them are scroll intent.
    if (event.altKey || event.metaKey || event.ctrlKey) return;

    const target = event.target;
    if (isTextEntryTarget(target)) return;

    // Anything that can still absorb the scroll gets to keep it.
    const horizontal = HORIZONTAL_KEYS.has(event.key);
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(target, horizontal)) return;

    event.preventDefault();
  }, {capture: true, passive: false});
})();</script><script data-bard-client-injected="true">(function() {
  // Ensure this script is executed only once
  if (window.firebaseAuthBridgeScriptLoaded) {
    return;
  }
  window.firebaseAuthBridgeScriptLoaded = true;

  let nextTokenPromiseId = 0;

  // Stores { resolve, reject } for ongoing token requests
  const pendingTokenPromises = {};

  // Listen for messages from the Host Application
  window.addEventListener('message', function(event) {

    const messageData = event.data;

  if (messageData && messageData.type === 'RESOLVE_NEW_FIREBASE_TOKEN') {
      const { success, token, error, promiseId } = messageData ?? {};
      if (pendingTokenPromises[promiseId]) {
        if (success) {
          pendingTokenPromises[promiseId].resolve(token);
        } else {
          pendingTokenPromises[promiseId].reject(new Error(error || 'Token refresh failed from host.'));
        }
        delete pendingTokenPromises[promiseId];
      }
    }
  });

  // Expose a function for the Generated App to request a new Firebase token
  window.requestNewFirebaseToken = function() {
    const currentPromiseId = nextTokenPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingTokenPromises[currentPromiseId] = { resolve, reject };
    });
    if (window.parent && window.parent !== window) {
      window.parent.postMessage({
        type: 'REQUEST_NEW_FIREBASE_TOKEN',
        promiseId: currentPromiseId
      }, '*');
    } else {
      pendingTokenPromises[currentPromiseId].reject(new Error('No parent window to request token from.'));
      delete pendingTokenPromises[currentPromiseId];
    }
    return promise;
  };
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
    <title>杰瑜的太空島 - AI 智慧樂齡賦能遊戲中心</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts Noto Sans TC -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&amp;display=swap" rel="stylesheet">
    <style>
        /* 基礎設定與字體縮放變數（標準 20px / 特大 24px） */
        :root {
            --font-scale: 1;
        }
        body.font-xl {
            --font-scale: 1.2;
        }
        html {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #0B132B;
            color: #F8F9FA;
            scroll-behavior: smooth;
        }
        body {
            font-size: calc(20px * var(--font-scale));
            background-color: #0B132B;
            background-image: 
                radial-gradient(2px 2px at 12% 18%, rgba(255, 255, 255, 0.7), transparent),
                radial-gradient(2px 2px at 28% 72%, rgba(0, 245, 212, 0.65), transparent),
                radial-gradient(1.5px 1.5px at 54% 25%, rgba(255, 183, 3, 0.75), transparent),
                radial-gradient(2px 2px at 78% 15%, rgba(255, 255, 255, 0.6), transparent),
                radial-gradient(2px 2px at 88% 64%, rgba(0, 245, 212, 0.55), transparent),
                radial-gradient(circle at 20% 10%, #1C2541 0%, #0B132B 55%, #060B19 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* 動態縮放文字類別 */
        .text-dyn-sm { font-size: calc(1rem * var(--font-scale)); }
        .text-dyn-base { font-size: calc(1.15rem * var(--font-scale)); }
        .text-dyn-lg { font-size: calc(1.35rem * var(--font-scale)); }
        .text-dyn-xl { font-size: calc(1.65rem * var(--font-scale)); }
        .text-dyn-2xl { font-size: calc(2.05rem * var(--font-scale)); }
        .text-dyn-3xl { font-size: calc(2.55rem * var(--font-scale)); }

        /* 太空島發光卡片效果 */
        .space-card {
            background: linear-gradient(145deg, rgba(28, 37, 65, 0.92), rgba(21, 30, 63, 0.96));
            border: 2px solid rgba(0, 245, 212, 0.32);
            box-shadow: 0 10px 32px rgba(0, 0, 0, 0.5), inset 0 1px 1px rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(12px);
            transition: all 0.25s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .space-card-hover:hover {
            transform: translateY(-4px);
            border-color: #00F5D4;
            box-shadow: 0 14px 36px rgba(0, 245, 212, 0.25), inset 0 1px 2px rgba(255, 255, 255, 0.22);
        }

        /* 長輩友善大按鈕（最小高度 >= 56px） */
        .btn-elder {
            min-height: 56px;
            transition: transform 0.12s ease, box-shadow 0.15s ease, filter 0.15s ease;
            box-shadow: 0 5px 0 rgba(0, 0, 0, 0.4);
            user-select: none;
            touch-action: manipulation;
        }
        .btn-elder:active {
            transform: translateY(3px);
            box-shadow: 0 2px 0 rgba(0, 0, 0, 0.4);
        }

        /* 翻牌動畫 CSS */
        .perspective-1000 {
            perspective: 1000px;
        }
        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.5s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
        }
        .card-flipped .card-inner {
            transform: rotateY(180deg);
        }
        .card-face {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border-radius: 1rem;
        }
        .card-back {
            background: linear-gradient(135deg, #1C2541, #0E4D64);
            border: 2.5px solid #00F5D4;
        }
        .card-front {
            background: linear-gradient(135deg, #F8F9FA, #E2E8F0);
            color: #0B132B;
            transform: rotateY(180deg);
            border: 3px solid #FFB703;
        }
        .card-matched .card-front {
            background: linear-gradient(135deg, #D1FAE5, #A7F3D0);
            border-color: #00F5D4;
            box-shadow: 0 0 20px rgba(0, 245, 212, 0.65);
        }

        /* 領航員小智呼吸光環 */
        @keyframes pulseSpace {
            0%, 100% { box-shadow: 0 0 16px rgba(0, 245, 212, 0.55); }
            50% { box-shadow: 0 0 30px rgba(0, 245, 212, 0.95), 0 0 12px rgba(255, 183, 3, 0.65); }
        }
        .navigator-ring {
            animation: pulseSpace 3s infinite ease-in-out;
        }

        /* 氣球微幅漂浮動畫 */
        @keyframes balloonBob {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-6px) scale(1.03); }
        }
        .balloon-pop-target {
            animation: balloonBob 1.6s infinite ease-in-out;
        }

        /* 自訂捲軸 */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #0B132B;
        }
        ::-webkit-scrollbar-thumb {
            background: #1C2541;
            border: 1px solid #00F5D4;
            border-radius: 6px;
        }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.-bottom-12{bottom:-3rem}.-right-12{right:-3rem}.top-0{top:0px}.z-40{z-index:40}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.my-auto{margin-top:auto;margin-bottom:auto}.mb-1{margin-bottom:0.25rem}.mb-1\.5{margin-bottom:0.375rem}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-5{margin-bottom:1.25rem}.mb-6{margin-bottom:1.5rem}.mb-7{margin-bottom:1.75rem}.mb-8{margin-bottom:2rem}.mt-3{margin-top:0.75rem}.mt-auto{margin-top:auto}.block{display:block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-14{height:3.5rem}.h-16{height:4rem}.h-2\.5{height:0.625rem}.h-20{height:5rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-52{height:13rem}.h-6{height:1.5rem}.h-8{height:2rem}.h-full{height:100%}.min-h-\[520px\]{min-height:520px}.min-h-screen{min-height:100vh}.w-14{width:3.5rem}.w-16{width:4rem}.w-2\.5{width:0.625rem}.w-20{width:5rem}.w-5{width:1.25rem}.w-52{width:13rem}.w-6{width:1.5rem}.w-8{width:2rem}.w-full{width:100%}.max-w-3xl{max-width:48rem}.max-w-7xl{max-width:80rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.flex-grow{flex-grow:1}@keyframes ping{75%, 100%{transform:scale(2);opacity:0}}.animate-ping{animation:ping 1s cubic-bezier(0, 0, 0.2, 1) infinite}.cursor-pointer{cursor:pointer}.select-all{-webkit-user-select:all;user-select:all}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-5{gap:1.25rem}.gap-6{gap:1.5rem}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.overflow-y-auto{overflow-y:auto}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-2{border-width:2px}.border-4{border-width:4px}.border-b-2{border-bottom-width:2px}.border-t-2{border-top-width:2px}.border-\[\#00F5D4\]{--tw-border-opacity:1;border-color:rgb(0 245 212 / var(--tw-border-opacity, 1))}.border-\[\#00F5D4\]\/30{border-color:rgb(0 245 212 / 0.3)}.border-\[\#00F5D4\]\/40{border-color:rgb(0 245 212 / 0.4)}.border-\[\#00F5D4\]\/50{border-color:rgb(0 245 212 / 0.5)}.border-\[\#00F5D4\]\/60{border-color:rgb(0 245 212 / 0.6)}.border-\[\#F8F9FA\]{--tw-border-opacity:1;border-color:rgb(248 249 250 / var(--tw-border-opacity, 1))}.border-\[\#FFB703\]{--tw-border-opacity:1;border-color:rgb(255 183 3 / var(--tw-border-opacity, 1))}.border-\[\#FFB703\]\/40{border-color:rgb(255 183 3 / 0.4)}.border-\[\#FFB703\]\/50{border-color:rgb(255 183 3 / 0.5)}.border-\[\#FFB703\]\/60{border-color:rgb(255 183 3 / 0.6)}.border-emerald-400\/40{border-color:rgb(52 211 153 / 0.4)}.border-emerald-400\/50{border-color:rgb(52 211 153 / 0.5)}.border-purple-400\/40{border-color:rgb(192 132 252 / 0.4)}.border-purple-400\/50{border-color:rgb(192 132 252 / 0.5)}.border-rose-400\/40{border-color:rgb(251 113 133 / 0.4)}.border-rose-400\/50{border-color:rgb(251 113 133 / 0.5)}.border-sky-400\/40{border-color:rgb(56 189 248 / 0.4)}.bg-\[\#00F5D4\]{--tw-bg-opacity:1;background-color:rgb(0 245 212 / var(--tw-bg-opacity, 1))}.bg-\[\#00F5D4\]\/10{background-color:rgb(0 245 212 / 0.1)}.bg-\[\#00F5D4\]\/15{background-color:rgb(0 245 212 / 0.15)}.bg-\[\#060B19\]{--tw-bg-opacity:1;background-color:rgb(6 11 25 / var(--tw-bg-opacity, 1))}.bg-\[\#070D1F\]{--tw-bg-opacity:1;background-color:rgb(7 13 31 / var(--tw-bg-opacity, 1))}.bg-\[\#0B132B\]\/80{background-color:rgb(11 19 43 / 0.8)}.bg-\[\#0B132B\]\/90{background-color:rgb(11 19 43 / 0.9)}.bg-\[\#0B132B\]\/95{background-color:rgb(11 19 43 / 0.95)}.bg-\[\#1C2541\]{--tw-bg-opacity:1;background-color:rgb(28 37 65 / var(--tw-bg-opacity, 1))}.bg-\[\#FFB703\]{--tw-bg-opacity:1;background-color:rgb(255 183 3 / var(--tw-bg-opacity, 1))}.bg-\[\#FFB703\]\/20{background-color:rgb(255 183 3 / 0.2)}.bg-black\/80{background-color:rgb(0 0 0 / 0.8)}.bg-cyan-500\/20{background-color:rgb(6 182 212 / 0.2)}.bg-emerald-500\/20{background-color:rgb(16 185 129 / 0.2)}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-purple-500\/20{background-color:rgb(168 85 247 / 0.2)}.bg-rose-500\/20{background-color:rgb(244 63 94 / 0.2)}.bg-rose-600{--tw-bg-opacity:1;background-color:rgb(225 29 72 / var(--tw-bg-opacity, 1))}.bg-sky-500\/20{background-color:rgb(14 165 233 / 0.2)}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-gradient-to-b{background-image:linear-gradient(to bottom, var(--tw-gradient-stops))}.bg-gradient-to-r{background-image:linear-gradient(to right, var(--tw-gradient-stops))}.bg-gradient-to-tr{background-image:linear-gradient(to top right, var(--tw-gradient-stops))}.from-\[\#00F5D4\]{--tw-gradient-from:#00F5D4 var(--tw-gradient-from-position);--tw-gradient-to:rgb(0 245 212 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-\[\#FFB703\]{--tw-gradient-from:#FFB703 var(--tw-gradient-from-position);--tw-gradient-to:rgb(255 183 3 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-amber-500{--tw-gradient-from:#f59e0b var(--tw-gradient-from-position);--tw-gradient-to:rgb(245 158 11 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-emerald-400{--tw-gradient-from:#34d399 var(--tw-gradient-from-position);--tw-gradient-to:rgb(52 211 153 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-emerald-500{--tw-gradient-from:#10b981 var(--tw-gradient-from-position);--tw-gradient-to:rgb(16 185 129 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-indigo-600{--tw-gradient-from:#4f46e5 var(--tw-gradient-from-position);--tw-gradient-to:rgb(79 70 229 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-sky-500{--tw-gradient-from:#0ea5e9 var(--tw-gradient-from-position);--tw-gradient-to:rgb(14 165 233 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-\[\#F8F9FA\]{--tw-gradient-to:rgb(248 249 250 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #F8F9FA var(--tw-gradient-via-position), var(--tw-gradient-to)}.via-cyan-500{--tw-gradient-to:rgb(6 182 212 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #06b6d4 var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-\[\#00F5D4\]{--tw-gradient-to:#00F5D4 var(--tw-gradient-to-position)}.to-\[\#FFB703\]{--tw-gradient-to:#FFB703 var(--tw-gradient-to-position)}.to-amber-400{--tw-gradient-to:#fbbf24 var(--tw-gradient-to-position)}.to-blue-600{--tw-gradient-to:#2563eb var(--tw-gradient-to-position)}.to-blue-700{--tw-gradient-to:#1d4ed8 var(--tw-gradient-to-position)}.to-cyan-400{--tw-gradient-to:#22d3ee var(--tw-gradient-to-position)}.to-emerald-400{--tw-gradient-to:#34d399 var(--tw-gradient-to-position)}.to-orange-400{--tw-gradient-to:#fb923c var(--tw-gradient-to-position)}.to-purple-600{--tw-gradient-to:#9333ea var(--tw-gradient-to-position)}.to-sky-400{--tw-gradient-to:#38bdf8 var(--tw-gradient-to-position)}.bg-clip-text{-webkit-background-clip:text;background-clip:text}.fill-current{fill:currentColor}.p-0\.5{padding:0.125rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-8{padding-top:2rem;padding-bottom:2rem}.pb-12{padding-bottom:3rem}.pb-5{padding-bottom:1.25rem}.pt-6{padding-top:1.5rem}.text-center{text-align:center}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-5xl{font-size:3rem;line-height:1}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-black{font-weight:900}.font-bold{font-weight:700}.font-normal{font-weight:400}.leading-relaxed{line-height:1.625}.tracking-wide{letter-spacing:0.025em}.text-\[\#00F5D4\]{--tw-text-opacity:1;color:rgb(0 245 212 / var(--tw-text-opacity, 1))}.text-\[\#0B132B\]{--tw-text-opacity:1;color:rgb(11 19 43 / var(--tw-text-opacity, 1))}.text-\[\#F8F9FA\]{--tw-text-opacity:1;color:rgb(248 249 250 / var(--tw-text-opacity, 1))}.text-\[\#FFB703\]{--tw-text-opacity:1;color:rgb(255 183 3 / var(--tw-text-opacity, 1))}.text-cyan-200{--tw-text-opacity:1;color:rgb(165 243 252 / var(--tw-text-opacity, 1))}.text-cyan-200\/90{color:rgb(165 243 252 / 0.9)}.text-emerald-300{--tw-text-opacity:1;color:rgb(110 231 183 / var(--tw-text-opacity, 1))}.text-emerald-400{--tw-text-opacity:1;color:rgb(52 211 153 / var(--tw-text-opacity, 1))}.text-purple-300{--tw-text-opacity:1;color:rgb(216 180 254 / var(--tw-text-opacity, 1))}.text-rose-300{--tw-text-opacity:1;color:rgb(253 164 175 / var(--tw-text-opacity, 1))}.text-sky-300{--tw-text-opacity:1;color:rgb(125 211 252 / var(--tw-text-opacity, 1))}.text-slate-200{--tw-text-opacity:1;color:rgb(226 232 240 / var(--tw-text-opacity, 1))}.text-slate-300{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-transparent{color:transparent}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.underline{-webkit-text-decoration-line:underline;text-decoration-line:underline}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[\#00F5D4\]\/30{--tw-shadow-color:rgb(0 245 212 / 0.3);--tw-shadow:var(--tw-shadow-colored)}.blur-2xl{--tw-blur:blur(40px);filter:var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-transform{transition-property:transform;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-700{transition-duration:700ms}.selection\:bg-\[\#00F5D4\] *::selection{--tw-bg-opacity:1;background-color:rgb(0 245 212 / var(--tw-bg-opacity, 1))}.selection\:text-\[\#0B132B\] *::selection{--tw-text-opacity:1;color:rgb(11 19 43 / var(--tw-text-opacity, 1))}.selection\:bg-\[\#00F5D4\]::selection{--tw-bg-opacity:1;background-color:rgb(0 245 212 / var(--tw-bg-opacity, 1))}.selection\:text-\[\#0B132B\]::selection{--tw-text-opacity:1;color:rgb(11 19 43 / var(--tw-text-opacity, 1))}.hover\:scale-105:hover{--tw-scale-x:1.05;--tw-scale-y:1.05;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.hover\:bg-amber-400:hover{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-500:hover{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-500:hover{--tw-bg-opacity:1;background-color:rgb(244 63 94 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-700:hover{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-800:hover{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.hover\:bg-teal-300:hover{--tw-bg-opacity:1;background-color:rgb(94 234 212 / var(--tw-bg-opacity, 1))}.hover\:from-indigo-500:hover{--tw-gradient-from:#6366f1 var(--tw-gradient-from-position);--tw-gradient-to:rgb(99 102 241 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.hover\:to-purple-500:hover{--tw-gradient-to:#a855f7 var(--tw-gradient-to-position)}.hover\:text-\[\#FFB703\]:hover{--tw-text-opacity:1;color:rgb(255 183 3 / var(--tw-text-opacity, 1))}.hover\:text-amber-300:hover{--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.focus\:border-\[\#00F5D4\]:focus{--tw-border-opacity:1;border-color:rgb(0 245 212 / var(--tw-border-opacity, 1))}.focus\:border-\[\#FFB703\]:focus{--tw-border-opacity:1;border-color:rgb(255 183 3 / var(--tw-border-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.group:hover .group-hover\:scale-110{--tw-scale-x:1.1;--tw-scale-y:1.1;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@media (min-width: 640px){.sm\:block{display:block}.sm\:h-24{height:6rem}.sm\:w-24{width:6rem}.sm\:w-auto{width:auto}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:flex-nowrap{flex-wrap:nowrap}.sm\:items-start{align-items:flex-start}.sm\:items-center{align-items:center}.sm\:gap-3{gap:0.75rem}.sm\:p-6{padding:1.5rem}.sm\:p-7{padding:1.75rem}.sm\:p-8{padding:2rem}.sm\:text-left{text-align:left}.sm\:text-5xl{font-size:3rem;line-height:1}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}}@media (min-width: 768px){.md\:w-auto{width:auto}.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.md\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.md\:flex-row{flex-direction:row}}@media (min-width: 1024px){.lg\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.lg\:flex-row{flex-direction:row}.lg\:items-center{align-items:center}}</style></head>
<body class="flex flex-col min-h-screen selection:bg-[#00F5D4] selection:text-[#0B132B]">

    <!-- 頂部導覽與無障礙控制列 -->
    <header class="sticky top-0 z-40 bg-[#0B132B]/95 backdrop-blur-md border-b-2 border-[#00F5D4]/40 shadow-xl">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- 機構品牌標題：杰瑜的太空島 -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="goHome()">
                <div class="w-14 h-14 rounded-2xl bg-gradient-to-tr from-[#00F5D4] via-cyan-500 to-blue-600 flex items-center justify-center text-3xl shadow-lg shadow-[#00F5D4]/30 shrink-0">
                    🏝️
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <span class="px-2.5 py-0.5 rounded-full bg-[#FFB703]/20 border border-[#FFB703] text-[#FFB703] text-xs sm:text-sm font-black">
                            🚀 太空樂齡基地
                        </span>
                    </div>
                    <h1 class="text-dyn-xl font-black tracking-wide bg-gradient-to-r from-[#00F5D4] via-[#F8F9FA] to-[#FFB703] bg-clip-text text-transparent">
                        杰瑜的太空島
                    </h1>
                    <p class="text-dyn-sm text-cyan-200/90 hidden sm:block">AI 智慧樂齡賦能遊戲中心</p>
                </div>
            </div>

            <!-- 無障礙與快捷控制按鈕群 (皆 >= 56px 高度) -->
            <div class="flex flex-wrap items-center gap-2.5 sm:gap-3">
                <!-- 回遊戲大廳按鈕 -->
                <button id="btn-back-lobby" onclick="goHome()" class="btn-elder px-5 py-3 rounded-2xl bg-[#FFB703] hover:bg-amber-400 text-[#0B132B] font-black text-dyn-base flex items-center gap-2">
                    <span>🛸</span> 回遊戲大廳
                </button>

                <!-- 字體大小切換 (標準 20px / 特大 24px) -->
                <button id="btn-font-toggle" onclick="toggleFontSize()" class="btn-elder px-5 py-3 rounded-2xl bg-[#1C2541] hover:bg-slate-800 border-2 border-[#00F5D4]/60 text-[#F8F9FA] font-bold text-dyn-base flex items-center gap-2" title="切換標準字體與特大字體">
                    <span>🔍</span> <span id="font-label">字體：標準 (20px)</span>
                </button>

                <!-- 語音與音效開關 -->
                <button id="btn-voice-toggle" onclick="toggleVoice()" class="btn-elder px-5 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 border-2 border-[#00F5D4] text-white font-black text-dyn-base flex items-center gap-2" title="開啟或關閉語音與音效">
                    <span id="voice-icon">🔊</span> <span id="voice-label">語音與音效：開啟</span>
                </button>

                <!-- 發布至 GitHub 按鈕 -->
                <button id="btn-open-github" onclick="openGithubModal()" class="btn-elder px-5 py-3 rounded-2xl bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 border-2 border-[#00F5D4] text-white font-black text-dyn-base flex items-center gap-2" title="將杰瑜的太空島部署至 GitHub (chrisw516jn-sketch)">
                    <svg class="w-6 h-6 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" clip-rule="evenodd"></path></svg>
                    <span>🚀 發布至 GitHub</span>
                </button>
            </div>
        </div>
    </header>

    <!-- 主內容區 -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 pt-6 pb-12">

        <!-- AI 領航員小智 專屬互動橫幅卡片 -->
        <section class="space-card rounded-3xl p-5 sm:p-6 mb-7 border-2 border-[#00F5D4]/60 relative overflow-hidden">
            <div class="absolute -right-12 -bottom-12 w-52 h-52 bg-[#00F5D4]/10 rounded-full blur-2xl pointer-events-none"></div>
            <div class="flex flex-col md:flex-row items-center justify-between gap-5">
                <div class="flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-4">
                    <!-- 小智太空頭像 -->
                    <button onclick="xiaozhiEncourage()" class="shrink-0 w-20 h-20 sm:w-24 sm:h-24 rounded-full bg-gradient-to-b from-[#00F5D4] to-blue-700 border-4 border-[#F8F9FA] flex items-center justify-center text-5xl navigator-ring hover:scale-105 transition-transform cursor-pointer" title="點我和領航員小智互動">
                        🤖
                    </button>
                    <div>
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-[#00F5D4]/15 border border-[#00F5D4]/50 text-[#00F5D4] text-dyn-sm font-black mb-2">
                            ✨ 杰瑜的太空島・AI 領航員小智
                        </div>
                        <p id="xiaozhi-text" class="text-dyn-lg text-[#F8F9FA] font-bold leading-relaxed">已為您開啟「杰瑜的太空島」GitHub 部署中心！您可以一鍵下載 index.html，或直接透過 API 推送到 chrisw516jn-sketch 的帳號喔！</p>
                    </div>
                </div>

                <!-- 聽小智說話按鈕 -->
                <div class="flex flex-wrap sm:flex-nowrap items-center gap-3 shrink-0 w-full md:w-auto justify-center">
                    <button onclick="replayXiaozhiVoice()" class="btn-elder w-full sm:w-auto px-6 py-3.5 rounded-2xl bg-[#00F5D4] hover:bg-teal-300 text-[#0B132B] font-black text-dyn-base flex items-center justify-center gap-2">
                        <span>🗣️</span> 聽小智說話
                    </button>
                    <button onclick="xiaozhiEncourage()" class="btn-elder w-full sm:w-auto px-5 py-3.5 rounded-2xl bg-[#1C2541] hover:bg-slate-700 border-2 border-[#FFB703] text-[#FFB703] font-black text-dyn-base flex items-center justify-center gap-2">
                        <span>🌟</span> 加油打氣
                    </button>
                </div>
            </div>
        </section>

        <!-- 認知能量儀表板 -->
        <section id="dashboard-section" class="space-card rounded-3xl p-5 sm:p-7 mb-8 relative overflow-hidden">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-5 mb-6">
                <div>
                    <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-[#1C2541] border border-[#00F5D4]/40 text-[#00F5D4] text-dyn-sm font-bold mb-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-[#00F5D4] animate-ping"></span>
                        杰瑜的太空島・每日認知能量儀表板
                    </div>
                    <h2 class="text-dyn-2xl font-black text-[#F8F9FA]">今日太空島腦力能量狀態</h2>
                </div>

                <!-- 收集星星與完成場次徽章 -->
                <div class="flex flex-wrap items-center gap-4">
                    <div class="flex items-center gap-3 bg-[#0B132B]/90 border-2 border-[#FFB703]/60 rounded-2xl px-5 py-3">
                        <div class="text-3xl">⭐</div>
                        <div>
                            <div class="text-dyn-sm text-slate-300">太空島能量星星</div>
                            <div class="text-dyn-xl font-black text-[#FFB703]"><span id="stat-stars">10</span> <span class="text-dyn-base font-normal text-slate-300">顆星星</span></div>
                        </div>
                    </div>

                    <div class="flex items-center gap-3 bg-[#0B132B]/90 border-2 border-[#00F5D4]/50 rounded-2xl px-5 py-3">
                        <div class="text-3xl">🏆</div>
                        <div>
                            <div class="text-dyn-sm text-slate-300">今日完成任務</div>
                            <div class="text-dyn-xl font-black text-[#00F5D4]"><span id="stat-completed">0</span> <span class="text-dyn-base font-normal text-slate-300">場訓練</span></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 三大認知維度進度條 -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-5">
                <!-- 記憶力 -->
                <div class="bg-[#0B132B]/80 border-2 border-sky-400/40 rounded-2xl p-4">
                    <div class="flex justify-between items-center mb-2">
                        <span class="font-bold text-dyn-lg text-sky-300 flex items-center gap-2">🧩 記憶力</span>
                        <span class="font-black text-dyn-xl text-[#F8F9FA]"><span id="score-memory">65</span> <span class="text-dyn-sm text-slate-400">/ 100</span></span>
                    </div>
                    <div class="w-full h-4 bg-slate-800 rounded-full overflow-hidden p-0.5">
                        <div id="bar-memory" class="h-full bg-gradient-to-r from-sky-500 to-[#00F5D4] rounded-full transition-all duration-700" style="width: 65%"></div>
                    </div>
                </div>

                <!-- 反應敏捷度 -->
                <div class="bg-[#0B132B]/80 border-2 border-emerald-400/40 rounded-2xl p-4">
                    <div class="flex justify-between items-center mb-2">
                        <span class="font-bold text-dyn-lg text-emerald-300 flex items-center gap-2">⚡ 反應敏捷度</span>
                        <span class="font-black text-dyn-xl text-[#F8F9FA]"><span id="score-reaction">68</span> <span class="text-dyn-sm text-slate-400">/ 100</span></span>
                    </div>
                    <div class="w-full h-4 bg-slate-800 rounded-full overflow-hidden p-0.5">
                        <div id="bar-reaction" class="h-full bg-gradient-to-r from-emerald-500 to-[#00F5D4] rounded-full transition-all duration-700" style="width: 68%"></div>
                    </div>
                </div>

                <!-- 邏輯專注力 -->
                <div class="bg-[#0B132B]/80 border-2 border-[#FFB703]/40 rounded-2xl p-4">
                    <div class="flex justify-between items-center mb-2">
                        <span class="font-bold text-dyn-lg text-[#FFB703] flex items-center gap-2">🧮 邏輯專注力</span>
                        <span class="font-black text-dyn-xl text-[#F8F9FA]"><span id="score-logic">62</span> <span class="text-dyn-sm text-slate-400">/ 100</span></span>
                    </div>
                    <div class="w-full h-4 bg-slate-800 rounded-full overflow-hidden p-0.5">
                        <div id="bar-logic" class="h-full bg-gradient-to-r from-amber-500 to-[#FFB703] rounded-full transition-all duration-700" style="width: 62%"></div>
                    </div>
                </div>
            </div>

            <!-- AI 認知狀態分析建議 -->
            <div class="bg-[#0B132B]/90 border border-[#00F5D4]/40 rounded-2xl p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                <div class="flex items-start sm:items-center gap-3">
                    <span class="text-2xl">📡</span>
                    <div>
                        <span class="font-black text-[#00F5D4] text-dyn-base">太空島領航分析：</span>
                        <span id="ai-analysis-text" class="text-[#F8F9FA] text-dyn-base">歡迎來到「杰瑜的太空島」！目前三大腦力能量平穩，建議先選擇「台灣味翻牌配對」或「傳統市場算數買菜」啟動今日的太空腦力航行！</span>
                    </div>
                </div>
                <button onclick="speakCurrentAnalysis()" class="btn-elder shrink-0 px-5 py-2.5 rounded-xl bg-[#1C2541] hover:bg-slate-700 border border-[#00F5D4] text-[#00F5D4] font-bold text-dyn-sm flex items-center gap-2">
                    <span>🔊</span> 朗讀分析
                </button>
            </div>
        </section>

        <!-- ==================== 遊戲大廳視圖 ==================== -->
        <section id="lobby-view">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
                <h2 class="text-dyn-2xl font-black text-[#F8F9FA] flex items-center gap-3">
                    <span class="text-[#FFB703]">🚀</span> 杰瑜的太空島・六大認知訓練艙
                </h2>
                <span class="text-dyn-base text-cyan-200">點選任一張大卡片即可進入挑戰</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- 遊戲 1：台灣味翻牌配對 -->
                <div onclick="launchGame('memory')" class="space-card space-card-hover rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-16 h-16 rounded-2xl bg-sky-500/20 border-2 border-[#00F5D4]/50 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                🧋
                            </div>
                            <span class="px-3.5 py-1 rounded-full bg-sky-500/20 border border-sky-400/40 text-sky-300 font-bold text-dyn-sm">訓練：記憶力</span>
                        </div>
                        <h3 class="text-dyn-xl font-black text-[#F8F9FA] mb-2">台灣味翻牌配對</h3>
                        <p class="text-dyn-base text-slate-300 mb-6 leading-relaxed">翻開珍珠奶茶、鳳梨酥、台北101、滷肉飯等台灣經典圖卡，找出相同的一對！</p>
                    </div>
                    <button class="btn-elder w-full py-3.5 rounded-2xl bg-gradient-to-r from-[#00F5D4] to-cyan-400 text-[#0B132B] font-black text-dyn-lg">
                        進入訓練艙 ▶
                    </button>
                </div>

                <!-- 遊戲 2：紅綠燈安全過馬路 -->
                <div onclick="launchGame('traffic')" class="space-card space-card-hover rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-16 h-16 rounded-2xl bg-emerald-500/20 border-2 border-emerald-400/50 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                🚦
                            </div>
                            <span class="px-3.5 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 font-bold text-dyn-sm">訓練：反應敏捷度</span>
                        </div>
                        <h3 class="text-dyn-xl font-black text-[#F8F9FA] mb-2">紅綠燈安全過馬路</h3>
                        <p class="text-dyn-base text-slate-300 mb-6 leading-relaxed">看準交通號誌！綠燈亮起時迅速按下「過馬路！」，紅燈與黃燈保持冷靜不搶快。</p>
                    </div>
                    <button class="btn-elder w-full py-3.5 rounded-2xl bg-gradient-to-r from-emerald-400 to-[#00F5D4] text-[#0B132B] font-black text-dyn-lg">
                        進入訓練艙 ▶
                    </button>
                </div>

                <!-- 遊戲 3：傳統市場算數買菜 -->
                <div onclick="launchGame('market')" class="space-card space-card-hover rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-16 h-16 rounded-2xl bg-[#FFB703]/20 border-2 border-[#FFB703]/60 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                🥬
                            </div>
                            <span class="px-3.5 py-1 rounded-full bg-[#FFB703]/20 border border-[#FFB703]/50 text-[#FFB703] font-bold text-dyn-sm">訓練：邏輯專注力</span>
                        </div>
                        <h3 class="text-dyn-xl font-black text-[#F8F9FA] mb-2">傳統市場算數買菜</h3>
                        <p class="text-dyn-base text-slate-300 mb-6 leading-relaxed">模擬菜市場買菜總金額計算，小智還會幫忙唸題目，輕鬆鍛鍊日常心算力！</p>
                    </div>
                    <button class="btn-elder w-full py-3.5 rounded-2xl bg-gradient-to-r from-[#FFB703] to-amber-400 text-[#0B132B] font-black text-dyn-lg">
                        進入訓練艙 ▶
                    </button>
                </div>

                <!-- 遊戲 4：色彩腦力大考驗 -->
                <div onclick="launchGame('stroop')" class="space-card space-card-hover rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-16 h-16 rounded-2xl bg-purple-500/20 border-2 border-purple-400/50 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                🎨
                            </div>
                            <span class="px-3.5 py-1 rounded-full bg-purple-500/20 border border-purple-400/40 text-purple-300 font-bold text-dyn-sm">訓練：邏輯專注力</span>
                        </div>
                        <h3 class="text-dyn-xl font-black text-[#F8F9FA] mb-2">色彩腦力大考驗</h3>
                        <p class="text-dyn-base text-slate-300 mb-6 leading-relaxed">不被文字字義干擾！仔細辨認螢幕上文字的「實際字體顏色」，活化大腦專注力。</p>
                    </div>
                    <button class="btn-elder w-full py-3.5 rounded-2xl bg-gradient-to-r from-[#00F5D4] to-sky-400 text-[#0B132B] font-black text-dyn-lg">
                        進入訓練艙 ▶
                    </button>
                </div>

                <!-- 遊戲 5：歡樂氣球拍拍樂 -->
                <div onclick="launchGame('balloon')" class="space-card space-card-hover rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-16 h-16 rounded-2xl bg-rose-500/20 border-2 border-rose-400/50 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                🎈
                            </div>
                            <span class="px-3.5 py-1 rounded-full bg-rose-500/20 border border-rose-400/40 text-rose-300 font-bold text-dyn-sm">訓練：反應敏捷度</span>
                        </div>
                        <h3 class="text-dyn-xl font-black text-[#F8F9FA] mb-2">歡樂氣球拍拍樂</h3>
                        <p class="text-dyn-base text-slate-300 mb-6 leading-relaxed">3x3 九宮格太空氣球陣！在限時 30 秒內拍破冒出的彩色氣球與太空寶石累積連擊。</p>
                    </div>
                    <button class="btn-elder w-full py-3.5 rounded-2xl bg-gradient-to-r from-[#FFB703] to-orange-400 text-[#0B132B] font-black text-dyn-lg">
                        進入訓練艙 ▶
                    </button>
                </div>

                <!-- 遊戲 6：幸運數字賓果盤 -->
                <div onclick="launchGame('bingo')" class="space-card space-card-hover rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-16 h-16 rounded-2xl bg-cyan-500/20 border-2 border-[#00F5D4]/50 flex items-center justify-center text-4xl group-hover:scale-110 transition-transform">
                                🔢
                            </div>
                            <span class="px-3.5 py-1 rounded-full bg-cyan-500/20 border border-[#00F5D4]/40 text-[#00F5D4] font-bold text-dyn-sm">訓練：記憶力</span>
                        </div>
                        <h3 class="text-dyn-xl font-black text-[#F8F9FA] mb-2">幸運數字賓果盤</h3>
                        <p class="text-dyn-base text-slate-300 mb-6 leading-relaxed">按下「抽號碼」聽小智報號，在賓果盤上點選對應數字，連成一條線就賓果過關！</p>
                    </div>
                    <button class="btn-elder w-full py-3.5 rounded-2xl bg-gradient-to-r from-emerald-400 to-[#00F5D4] text-[#0B132B] font-black text-dyn-lg">
                        進入訓練艙 ▶
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== 遊戲遊玩舞台容器 ==================== -->
        <section id="game-stage" class="hidden space-card rounded-3xl p-5 sm:p-8 min-h-[520px] relative border-2 border-[#00F5D4]">
            <!-- 遊戲頂部標題列 -->
            <div class="flex flex-wrap items-center justify-between gap-4 pb-5 mb-6 border-b-2 border-[#00F5D4]/30">
                <div class="flex items-center gap-3">
                    <span id="stage-icon" class="text-4xl sm:text-5xl">🎮</span>
                    <div>
                        <div class="text-dyn-sm font-bold text-[#FFB703]">杰瑜的太空島・訓練進行中</div>
                        <h2 id="stage-title" class="text-dyn-2xl font-black text-[#F8F9FA]">遊戲名稱</h2>
                        <p id="stage-subtitle" class="text-dyn-base text-cyan-200">遊戲說明</p>
                    </div>
                </div>
                <button onclick="goHome()" class="btn-elder px-6 py-3.5 rounded-2xl bg-[#FFB703] hover:bg-amber-400 text-[#0B132B] font-black text-dyn-lg flex items-center gap-2">
                    <span>🛸</span> 回遊戲大廳
                </button>
            </div>

            <!-- 動態遊戲內容區 -->
            <div id="game-content" class="w-full"></div>
        </section>

    </main>

    <!-- 頁尾機構資訊 -->
    <footer class="bg-[#070D1F] border-t-2 border-[#00F5D4]/30 py-8 px-4 mt-auto">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
            <div>
                <div class="text-dyn-lg font-black text-[#00F5D4] mb-1">
                    🏝️ 杰瑜的太空島｜AI 智慧樂齡賦能遊戲中心
                </div>
                <p class="text-dyn-sm text-slate-300">
                    每天動動腦、快樂常微笑，讓 AI 領航員小智陪伴長輩健康樂活每一天！
                </p>
            </div>
            <div class="flex flex-wrap items-center justify-center gap-3">
                <button onclick="openGithubModal()" class="btn-elder px-4 py-2.5 rounded-2xl bg-[#1C2541] hover:bg-slate-800 border-2 border-[#00F5D4]/60 text-[#00F5D4] text-dyn-sm font-black flex items-center gap-2">
                    <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" clip-rule="evenodd"></path></svg>
                    GitHub 部署中心 (chrisw516jn-sketch)
                </button>
                <div class="px-4 py-2.5 rounded-2xl bg-[#1C2541] border border-[#FFB703]/40 text-[#FFB703] text-dyn-sm font-bold">
                    🚀 樂齡認知賦能專屬平台
                </div>
            </div>
        </div>
    </footer>

    <!-- ==================== GitHub 發布與整合中心彈窗 ==================== -->
    <div id="github-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto hidden" role="dialog" aria-modal="true" aria-labelledby="gh-modal-title">
        <div class="space-card rounded-3xl w-full max-w-3xl p-6 sm:p-8 border-2 border-[#00F5D4] shadow-2xl my-auto relative">
            <!-- 彈窗標題列 -->
            <div class="flex flex-wrap items-center justify-between gap-4 pb-5 mb-6 border-b-2 border-[#00F5D4]/30">
                <div class="flex items-center gap-3">
                    <div class="w-14 h-14 rounded-2xl bg-gradient-to-tr from-indigo-600 to-[#00F5D4] flex items-center justify-center text-white shadow-lg shrink-0">
                        <svg class="w-8 h-8 fill-current" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" clip-rule="evenodd"></path></svg>
                    </div>
                    <div>
                        <div class="inline-flex items-center gap-2 px-3 py-0.5 rounded-full bg-[#00F5D4]/15 border border-[#00F5D4]/40 text-[#00F5D4] text-xs sm:text-sm font-black mb-1">
                            綁定帳號：<a href="https://github.com/chrisw516jn-sketch" target="_blank" rel="noopener noreferrer" class="underline hover:text-[#FFB703]">@chrisw516jn-sketch</a>
                        </div>
                        <h2 id="gh-modal-title" class="text-dyn-xl font-black text-[#F8F9FA]">GitHub 一鍵部署與整合中心</h2>
                    </div>
                </div>
                <button onclick="closeGithubModal()" class="btn-elder px-5 py-3 rounded-2xl bg-rose-600 hover:bg-rose-500 text-white font-black text-dyn-base">
                    ✕ 關閉視窗
                </button>
            </div>

            <!-- 三大分頁切換按鈕 -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-6">
                <button id="gh-tab-btn-download" onclick="switchGithubTab('download')" class="btn-elder px-4 py-3.5 rounded-2xl bg-[#00F5D4] text-[#0B132B] font-black text-dyn-base flex items-center justify-center gap-2">
                    <span>📥</span> 1. 一鍵下載 index.html
                </button>
                <button id="gh-tab-btn-api" onclick="switchGithubTab('api')" class="btn-elder px-4 py-3.5 rounded-2xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-black text-dyn-base flex items-center justify-center gap-2">
                    <span>⚡</span> 2. API 自動推送上線
                </button>
                <button id="gh-tab-btn-cli" onclick="switchGithubTab('cli')" class="btn-elder px-4 py-3.5 rounded-2xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-black text-dyn-base flex items-center justify-center gap-2">
                    <span>💻</span> 3. Git 終端機指令
                </button>
            </div>

            <!-- 分頁 1：一鍵下載 index.html -->
            <div id="gh-panel-download" class="space-y-5">
                <div class="bg-[#0B132B]/90 border-2 border-[#00F5D4]/40 rounded-2xl p-5">
                    <h3 class="text-dyn-lg font-black text-[#00F5D4] mb-2">最簡單免設定！直接下載完整單檔網頁並上傳 GitHub</h3>
                    <p class="text-dyn-base text-slate-200 leading-relaxed mb-5">
                        點擊下方按鈕可立即將「杰瑜的太空島」完整程式碼打包為純淨的 <code class="px-2 py-0.5 rounded bg-slate-800 text-[#FFB703]">index.html</code>（自動排除臨時彈窗狀態），接著上傳至您的 GitHub 儲存庫並開啟 GitHub Pages 即可產生公開網址！
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4">
                        <button onclick="downloadStandaloneHtml()" class="btn-elder flex-1 py-4 px-6 rounded-2xl bg-gradient-to-r from-[#00F5D4] to-emerald-400 text-[#0B132B] font-black text-dyn-lg flex items-center justify-center gap-2">
                            <span>⬇️</span> 下載完整 index.html
                        </button>
                        <a href="https://github.com/new?name=jieyu-space-island-game-hub&amp;description=%E6%9D%B0%E7%91%9C%E7%9A%84%E5%A4%AA%E7%A9%BA%E5%B3%B6+-+AI+%E6%99%BA%E6%85%A7%E6%A8%82%E9%BD%A1%E8%B3%A6%E8%83%BD%E9%81%8A%E6%88%B2%E4%B8%AD%E5%BF%83" target="_blank" rel="noopener noreferrer" class="btn-elder flex-1 py-4 px-6 rounded-2xl bg-[#FFB703] hover:bg-amber-400 text-[#0B132B] font-black text-dyn-lg flex items-center justify-center gap-2">
                            <span>➕</span> 前往建立 GitHub 儲存庫
                        </a>
                    </div>
                </div>

                <div class="bg-[#0B132B]/80 border border-[#FFB703]/40 rounded-2xl p-4 text-dyn-sm text-slate-300 space-y-2">
                    <div class="font-black text-[#FFB703]">📋 上傳與開啟網頁步驟提示：</div>
                    <div>1. 點選「前往建立 GitHub 儲存庫」，確認 Owner 為 <strong class="text-white">chrisw516jn-sketch</strong>，按 <strong class="text-white">Create repository</strong>。</div>
                    <div>2. 點擊 <strong class="text-white">uploading an existing file</strong>，將剛下載的 <strong class="text-[#00F5D4]">index.html</strong> 拖曳進去並按 <strong class="text-white">Commit changes</strong>。</div>
                    <div>3. 進入儲存庫的 <strong class="text-white">Settings → Pages</strong>，將 Branch 設為 <strong class="text-white">main</strong> 並儲存，即可獲得專屬網址！</div>
                </div>
            </div>

            <!-- 分頁 2：API 自動推送至 GitHub -->
            <div id="gh-panel-api" class="hidden space-y-4">
                <div class="bg-[#0B132B]/90 border-2 border-[#00F5D4]/40 rounded-2xl p-5 space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <h3 class="text-dyn-lg font-black text-[#00F5D4]">透過 GitHub REST API 直接建立儲存庫並推送</h3>
                        <a href="https://github.com/settings/tokens/new?scopes=repo&amp;description=JieyuSpaceIslandDeploy" target="_blank" rel="noopener noreferrer" class="text-dyn-sm font-bold text-[#FFB703] underline hover:text-amber-300">
                            🔑 點此取得 GitHub Token (勾選 repo 權限) ↗
                        </a>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-dyn-sm font-bold text-slate-300 mb-1.5">GitHub 帳號 (Owner)</label>
                            <input id="gh-owner-input" type="text" value="chrisw516jn-sketch" class="w-full px-4 py-3 rounded-xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-bold text-dyn-base focus:outline-none focus:border-[#00F5D4]">
                        </div>
                        <div>
                            <label class="block text-dyn-sm font-bold text-slate-300 mb-1.5">儲存庫名稱 (Repository)</label>
                            <input id="gh-repo-input" type="text" value="jieyu-space-island-game-hub" class="w-full px-4 py-3 rounded-xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-bold text-dyn-base focus:outline-none focus:border-[#00F5D4]">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-dyn-sm font-bold text-slate-300 mb-1.5">分支名稱 (Branch)</label>
                            <input id="gh-branch-input" type="text" value="main" class="w-full px-4 py-3 rounded-xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-bold text-dyn-base focus:outline-none focus:border-[#00F5D4]">
                        </div>
                        <div>
                            <label class="block text-dyn-sm font-bold text-slate-300 mb-1.5">提交訊息 (Commit Message)</label>
                            <input id="gh-msg-input" type="text" value="Deploy 杰瑜的太空島 - AI 智慧樂齡賦能遊戲中心" class="w-full px-4 py-3 rounded-xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-bold text-dyn-base focus:outline-none focus:border-[#00F5D4]">
                        </div>
                    </div>

                    <div>
                        <label class="block text-dyn-sm font-bold text-slate-300 mb-1.5">GitHub Personal Access Token (PAT)</label>
                        <input id="gh-token-input" type="password" placeholder="貼上 ghp_... 或 github_pat_... 權杖（僅在您的瀏覽器本地執行，不會傳送至第三方）" class="w-full px-4 py-3 rounded-xl bg-[#1C2541] border-2 border-[#FFB703]/60 text-[#F8F9FA] font-bold text-dyn-base focus:outline-none focus:border-[#FFB703]">
                    </div>

                    <button id="gh-push-btn" onclick="pushToGithubViaApi()" class="btn-elder w-full py-4 rounded-2xl bg-gradient-to-r from-[#00F5D4] to-cyan-400 text-[#0B132B] font-black text-dyn-lg flex items-center justify-center gap-2">
                        <span>🚀</span> 一鍵推送並建立儲存庫
                    </button>

                    <!-- 執行結果訊息框 -->
                    <div id="gh-api-status" class="hidden rounded-2xl p-4 border-2 text-dyn-base leading-relaxed"></div>
                </div>
            </div>

            <!-- 分頁 3：Git 終端機指令 -->
            <div id="gh-panel-cli" class="hidden space-y-4">
                <div class="bg-[#0B132B]/90 border-2 border-[#00F5D4]/40 rounded-2xl p-5">
                    <div class="flex flex-wrap items-center justify-between gap-3 mb-3">
                        <h3 class="text-dyn-lg font-black text-[#00F5D4]">本機 Git 終端機部署指令 (chrisw516jn-sketch)</h3>
                        <button onclick="copyGitCommands()" class="btn-elder px-5 py-2.5 rounded-xl bg-[#FFB703] hover:bg-amber-400 text-[#0B132B] font-black text-dyn-sm flex items-center gap-2">
                            <span>📋</span> 複製全部指令
                        </button>
                    </div>
                    <p class="text-dyn-sm text-slate-300 mb-3">
                        若您習慣使用電腦終端機（Terminal / Git Bash），請先將下載的 <code class="text-[#FFB703]">index.html</code> 放入資料夾中，再執行以下指令：
                    </p>
                    <pre id="gh-cli-code" class="p-4 rounded-2xl bg-[#060B19] border border-[#00F5D4]/30 text-[#00F5D4] font-mono text-sm sm:text-base overflow-x-auto leading-relaxed select-all">git init
git add index.html
git commit -m "Deploy 杰瑜的太空島 - AI 智慧樂齡賦能遊戲中心"
git branch -M main
git remote add origin https://github.com/chrisw516jn-sketch/jieyu-space-island-game-hub.git
git push -u origin main</pre>
                    <div id="gh-copy-feedback" class="hidden mt-3 text-dyn-sm font-bold text-emerald-400">
                        ✅ 已將 Git 部署指令複製到剪貼簿囉！
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== JavaScript 核心邏輯 ==================== -->
    <script>
        /* =========================================================
           1. 全域狀態與太空島認知數據管理
           ========================================================= */
        const appState = {
            fontLarge: false,
            voiceEnabled: true,
            completedGames: 0,
            stars: 10,
            scores: {
                memory: 65,
                reaction: 68,
                logic: 62
            },
            currentGame: null,
            lastSpokenText: "歡迎登陸「杰瑜的太空島」！我是您的專屬 AI 領航員小智，今天準備好一起動動腦、收集太空能量星星了嗎？",
            activeTimers: []
        };

        function clearAllTimers() {
            appState.activeTimers.forEach(id => {
                clearInterval(id);
                clearTimeout(id);
            });
            appState.activeTimers = [];
        }

        function registerInterval(fn, ms) {
            const id = setInterval(fn, ms);
            appState.activeTimers.push(id);
            return id;
        }

        function registerTimeout(fn, ms) {
            const id = setTimeout(fn, ms);
            appState.activeTimers.push(id);
            return id;
        }

        /* =========================================================
           2. Web Audio API 合成音效引擎
           ========================================================= */
        let audioCtx = null;

        function getAudioContext() {
            if (!audioCtx) {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContext();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            return audioCtx;
        }

        const SoundFX = {
            click() {
                if (!appState.voiceEnabled) return;
                try {
                    const ctx = getAudioContext();
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(540, ctx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(320, ctx.currentTime + 0.08);
                    gain.gain.setValueAtTime(0.18, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.08);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.09);
                } catch (e) {}
            },
            correct() {
                if (!appState.voiceEnabled) return;
                try {
                    const ctx = getAudioContext();
                    const notes = [587.33, 880]; // D5 -> A5 柔和風鈴雙音
                    notes.forEach((freq, idx) => {
                        const osc = ctx.createOscillator();
                        const gain = ctx.createGain();
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(freq, ctx.currentTime + idx * 0.11);
                        gain.gain.setValueAtTime(0.25, ctx.currentTime + idx * 0.11);
                        gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + idx * 0.11 + 0.25);
                        osc.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(ctx.currentTime + idx * 0.11);
                        osc.stop(ctx.currentTime + idx * 0.11 + 0.26);
                    });
                } catch (e) {}
            },
            gentleWrong() {
                if (!appState.voiceEnabled) return;
                try {
                    const ctx = getAudioContext();
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(250, ctx.currentTime);
                    osc.frequency.linearRampToValueAtTime(200, ctx.currentTime + 0.22);
                    gain.gain.setValueAtTime(0.18, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.24);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.25);
                } catch (e) {}
            },
            pop() {
                if (!appState.voiceEnabled) return;
                try {
                    const ctx = getAudioContext();
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(400, ctx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(1020, ctx.currentTime + 0.06);
                    gain.gain.setValueAtTime(0.3, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.07);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.08);
                } catch (e) {}
            },
            win() {
                if (!appState.voiceEnabled) return;
                try {
                    const ctx = getAudioContext();
                    const chord = [523.25, 659.25, 783.99, 1046.50];
                    chord.forEach((freq, i) => {
                        const osc = ctx.createOscillator();
                        const gain = ctx.createGain();
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(freq, ctx.currentTime + i * 0.1);
                        gain.gain.setValueAtTime(0.24, ctx.currentTime + i * 0.1);
                        gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + i * 0.1 + 0.45);
                        osc.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(ctx.currentTime + i * 0.1);
                        osc.stop(ctx.currentTime + i * 0.1 + 0.46);
                    });
                } catch (e) {}
            }
        };

        /* =========================================================
           3. Web Speech API 國語語音朗讀與小智互動
           ========================================================= */
        function speakText(text) {
            appState.lastSpokenText = text;
            if (!appState.voiceEnabled || !('speechSynthesis' in window)) return;
            try {
                window.speechSynthesis.cancel();
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = 'zh-TW';
                utterance.rate = 0.92;
                utterance.pitch = 1.05;
                window.speechSynthesis.speak(utterance);
            } catch (e) {}
        }

        function xiaozhiSay(message, shouldSpeak = true) {
            const textEl = document.getElementById('xiaozhi-text');
            textEl.textContent = message;
            if (shouldSpeak) {
                speakText(message);
            }
        }

        function replayXiaozhiVoice() {
            SoundFX.click();
            speakText(appState.lastSpokenText);
        }

        function xiaozhiEncourage() {
            SoundFX.click();
            const quotes = [
                "歡迎來到杰瑜的太空島！您今天的表現非常棒喔，慢慢來、不著急，享受動動腦的樂趣！",
                "多動腦、多微笑，大腦就像閃亮的星星一樣充滿活力！領航員小智一直陪著您喔！",
                "您在杰瑜的太空島表現真是太優秀了！累了的話記得喝口溫開水休息一下再繼續喔！",
                "每一次練習都是大腦最好的太空能量補給，給自己一個大大的掌聲吧！"
            ];
            const pick = quotes[Math.floor(Math.random() * quotes.length)];
            xiaozhiSay(pick, true);
        }

        /* =========================================================
           4. 無障礙切換與認知儀表板更新
           ========================================================= */
        function toggleFontSize() {
            SoundFX.click();
            appState.fontLarge = !appState.fontLarge;
            document.body.classList.toggle('font-xl', appState.fontLarge);
            document.getElementById('font-label').textContent = appState.fontLarge ? '字體：特大 (24px)' : '字體：標準 (20px)';
            xiaozhiSay(appState.fontLarge ? "已為您切換成特大字體 24 級字，在杰瑜的太空島看字是不是更清楚了呢？" : "已切換回標準字體囉！");
        }

        function toggleVoice() {
            appState.voiceEnabled = !appState.voiceEnabled;
            const btn = document.getElementById('btn-voice-toggle');
            const icon = document.getElementById('voice-icon');
            const label = document.getElementById('voice-label');

            if (appState.voiceEnabled) {
                btn.className = "btn-elder px-5 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 border-2 border-[#00F5D4] text-white font-black text-dyn-base flex items-center gap-2";
                icon.textContent = "🔊";
                label.textContent = "語音與音效：開啟";
                SoundFX.correct();
                xiaozhiSay("語音與音效已經開啟囉！領航員小智會隨時唸題目與鼓勵您。");
            } else {
                window.speechSynthesis && window.speechSynthesis.cancel();
                btn.className = "btn-elder px-5 py-3 rounded-2xl bg-[#1C2541] hover:bg-slate-700 border-2 border-slate-500 text-slate-300 font-black text-dyn-base flex items-center gap-2";
                icon.textContent = "🔇";
                label.textContent = "語音與音效：靜音";
            }
        }

        function updateDashboard(dimension, pointsAdded, starsEarned = 5) {
            appState.completedGames += 1;
            appState.stars += starsEarned;

            if (dimension && appState.scores[dimension] !== undefined) {
                appState.scores[dimension] = Math.min(100, appState.scores[dimension] + pointsAdded);
            }

            document.getElementById('stat-completed').textContent = appState.completedGames;
            document.getElementById('stat-stars').textContent = appState.stars;
            
            ['memory', 'reaction', 'logic'].forEach(key => {
                const val = appState.scores[key];
                document.getElementById(`score-${key}`).textContent = val;
                document.getElementById(`bar-${key}`).style.width = `${val}%`;
            });

            const { memory, reaction, logic } = appState.scores;
            let advice = "";
            if (appState.completedGames >= 3) {
                advice = `太厲害了！您在「杰瑜的太空島」已完成 ${appState.completedGames} 項訓練，累積 ${appState.stars} 顆能量星星，大腦活力滿分！`;
            } else if (memory <= reaction && memory <= logic) {
                advice = "您的反應與邏輯都很出色！接下來可以在杰瑜的太空島試試「台灣味翻牌配對」或「幸運數字賓果盤」，讓記憶力也一起升級！";
            } else if (reaction <= memory && reaction <= logic) {
                advice = "記憶力表現優異！建議接著挑戰「紅綠燈安全過馬路」或「歡樂氣球拍拍樂」，訓練反應敏捷度！";
            } else {
                advice = "手感正熱！推薦體驗「傳統市場算數買菜」或「色彩腦力大考驗」，活絡邏輯專注力！";
            }
            document.getElementById('ai-analysis-text').textContent = advice;
        }

        function speakCurrentAnalysis() {
            SoundFX.click();
            const text = document.getElementById('ai-analysis-text').textContent;
            speakText(text);
        }

        /* =========================================================
           5. 頁面視圖切換控制
           ========================================================= */
        function goHome() {
            SoundFX.click();
            clearAllTimers();
            appState.currentGame = null;
            document.getElementById('lobby-view').classList.remove('hidden');
            document.getElementById('game-stage').classList.add('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
            xiaozhiSay("歡迎回到「杰瑜的太空島」遊戲大廳！想挑戰哪一個訓練艙都可以點選喔。");
        }

        function launchGame(gameId) {
            SoundFX.click();
            clearAllTimers();
            appState.currentGame = gameId;

            document.getElementById('lobby-view').classList.add('hidden');
            document.getElementById('game-stage').classList.remove('hidden');
            
            const stageEl = document.getElementById('game-stage');
            stageEl.scrollIntoView({ behavior: 'smooth', block: 'start' });

            const games = {
                memory: initMemoryGame,
                traffic: initTrafficGame,
                market: initMarketGame,
                stroop: initStroopGame,
                balloon: initBalloonGame,
                bingo: initBingoGame
            };

            if (games[gameId]) {
                games[gameId]();
            }
        }

        /* =========================================================
           遊戲 1：台灣味翻牌配對 (4x3 網格，6組懷舊台灣圖卡)
           ========================================================= */
        function initMemoryGame() {
            document.getElementById('stage-icon').textContent = '🧋';
            document.getElementById('stage-title').textContent = '台灣味翻牌配對';
            document.getElementById('stage-subtitle').textContent = '找出相同的兩張台灣經典圖卡（共 6 組配對），活化大腦記憶力！';

            const taiwanItems = [
                { icon: '🧋', name: '珍珠奶茶' },
                { icon: '🍍', name: '鳳梨酥' },
                { icon: '🏙️', name: '台北101' },
                { icon: '🍚', name: '滷肉飯' },
                { icon: '🏮', name: '紅燈籠' },
                { icon: '🐻', name: '台灣黑熊' }
            ];

            let cards = [];
            let flippedIndices = [];
            let matchedPairs = 0;
            let isLocked = false;

            function renderBoard() {
                clearAllTimers();
                flippedIndices = [];
                matchedPairs = 0;
                isLocked = false;

                cards = [...taiwanItems, ...taiwanItems]
                    .sort(() => Math.random() - 0.5)
                    .map((item, index) => ({ ...item, id: index, matched: false }));

                const container = document.getElementById('game-content');
                container.innerHTML = `
                    <div class="flex flex-wrap items-center justify-between gap-4 mb-6 bg-[#0B132B]/80 p-4 rounded-2xl border border-[#00F5D4]/40">
                        <div class="text-dyn-lg font-black text-[#00F5D4]">
                            已配對組數：<span id="mem-match-count" class="text-[#FFB703]">0</span> / 6 組
                        </div>
                        <div class="flex flex-wrap items-center gap-3">
                            <button id="mem-hint" class="btn-elder px-5 py-2.5 rounded-2xl bg-[#FFB703] hover:bg-amber-400 text-[#0B132B] font-black text-dyn-base flex items-center gap-2">
                                💡 偷看提示 2 秒
                            </button>
                            <button id="mem-restart" class="btn-elder px-5 py-2.5 rounded-2xl bg-[#1C2541] hover:bg-slate-700 border border-[#00F5D4] text-[#F8F9FA] font-bold text-dyn-base">
                                🔄 重新洗牌
                            </button>
                        </div>
                    </div>

                    <div id="memory-grid" class="grid grid-cols-3 sm:grid-cols-4 gap-3 sm:gap-4 max-w-4xl mx-auto">
                        ${cards.map((card, idx) => `
                            <div id="mem-card-${idx}" onclick="window._flipMemCard(${idx})" class="perspective-1000 h-32 sm:h-40 cursor-pointer">
                                <div class="card-inner">
                                    <div class="card-face card-back shadow-lg">
                                        <span class="text-3xl sm:text-4xl mb-1">🏝️</span>
                                        <span class="text-dyn-sm font-bold text-[#00F5D4]">點我翻開</span>
                                    </div>
                                    <div class="card-face card-front shadow-lg px-2 text-center">
                                        <span class="text-4xl sm:text-6xl mb-1">${card.icon}</span>
                                        <span class="text-dyn-base font-black text-[#0B132B]">${card.name}</span>
                                    </div>
                                </div>
                            </div>
                        `).join('')}
                    </div>
                `;

                document.getElementById('mem-restart').onclick = () => { SoundFX.click(); renderBoard(); };
                document.getElementById('mem-hint').onclick = showHint;
            }

            function showHint() {
                if (isLocked) return;
                SoundFX.click();
                isLocked = true;
                xiaozhiSay("領航員小智幫您把卡片打開 2 秒鐘，趕快記住台灣美食與地標的位置喔！");
                cards.forEach((c, idx) => {
                    if (!c.matched) {
                        document.getElementById(`mem-card-${idx}`).classList.add('card-flipped');
                    }
                });
                registerTimeout(() => {
                    cards.forEach((c, idx) => {
                        if (!c.matched && !flippedIndices.includes(idx)) {
                            document.getElementById(`mem-card-${idx}`).classList.remove('card-flipped');
                        }
                    });
                    isLocked = false;
                }, 2000);
            }

            window._flipMemCard = function(idx) {
                if (isLocked || cards[idx].matched || flippedIndices.includes(idx)) return;
                SoundFX.click();

                const cardEl = document.getElementById(`mem-card-${idx}`);
                cardEl.classList.add('card-flipped');
                flippedIndices.push(idx);

                if (flippedIndices.length === 2) {
                    isLocked = true;
                    const [firstIdx, secondIdx] = flippedIndices;
                    if (cards[firstIdx].name === cards[secondIdx].name) {
                        SoundFX.correct();
                        cards[firstIdx].matched = true;
                        cards[secondIdx].matched = true;
                        document.getElementById(`mem-card-${firstIdx}`).classList.add('card-matched');
                        document.getElementById(`mem-card-${secondIdx}`).classList.add('card-matched');
                        matchedPairs++;
                        document.getElementById('mem-match-count').textContent = matchedPairs;
                        flippedIndices = [];
                        isLocked = false;

                        if (matchedPairs === taiwanItems.length) {
                            SoundFX.win();
                            updateDashboard('memory', 8, 5);
                            xiaozhiSay(`太棒了！您在杰瑜的太空島把全部 6 組台灣味圖卡都配對成功了，記憶力一級棒！`);
                            registerTimeout(() => {
                                document.getElementById('memory-grid').insertAdjacentHTML('beforebegin', `
                                    <div class="mb-6 p-6 rounded-3xl bg-emerald-950/90 border-2 border-[#00F5D4] text-center">
                                        <div class="text-4xl mb-2">🎉 恭喜完成 6 組台灣味配對！</div>
                                        <p class="text-dyn-lg text-[#F8F9FA] mb-4">記憶力 +8 分、獲得 5 顆太空星星！</p>
                                        <button onclick="launchGame('memory')" class="btn-elder px-8 py-3.5 rounded-2xl bg-[#00F5D4] text-[#0B132B] font-black text-dyn-lg">再玩一局 🔄</button>
                                    </div>
                                `);
                            }, 350);
                        } else {
                            xiaozhiSay(`水喔！成功配對「${cards[firstIdx].name}」！`, true);
                        }
                    } else {
                        SoundFX.gentleWrong();
                        registerTimeout(() => {
                            document.getElementById(`mem-card-${firstIdx}`).classList.remove('card-flipped');
                            document.getElementById(`mem-card-${secondIdx}`).classList.remove('card-flipped');
                            flippedIndices = [];
                            isLocked = false;
                        }, 1000);
                    }
                }
            };

            xiaozhiSay("歡迎來到杰瑜的太空島「台灣味翻牌配對」！點選兩張一樣的圖卡就能配對成功喔！");
            renderBoard();
        }

        /* =========================================================
           遊戲 2：紅綠燈安全過馬路 (5 回合反應測驗)
           ========================================================= */
        function initTrafficGame() {
            document.getElementById('stage-icon').textContent = '🚦';
            document.getElementById('stage-title').textContent = '紅綠燈安全過馬路';
            document.getElementById('stage-subtitle').textContent = '紅燈停、黃燈等、綠燈行！看到綠燈亮起請立刻按下「過馬路！」大按鈕！';

            let state = 'idle';
            let greenStartTime = 0;
            let round = 0;
            const maxRounds = 5;
            let reactionTimes = [];

            const container = document.getElementById('game-content');
            container.innerHTML = `
                <div class="max-w-2xl mx-auto text-center">
                    <div class="mb-5 flex justify-center">
                        <span class="px-5 py-2 rounded-full bg-[#0B132B] border border-[#00F5D4]/50 text-[#00F5D4] font-black text-dyn-base">
                            測驗回合：<span id="tf-round" class="text-[#FFB703]">0</span> / ${maxRounds} 回合
                        </span>
                    </div>

                    <!-- 紅黃綠三燈號誌箱 -->
                    <div class="inline-flex flex-row items-center gap-5 sm:gap-8 bg-[#070C1D] p-6 sm:p-8 rounded-3xl border-4 border-slate-700 shadow-2xl mb-6">
                        <div class="flex flex-col items-center gap-2">
                            <div id="light-red" class="w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-red-950 border-4 border-red-900 flex items-center justify-center text-4xl opacity-35 transition-all">🛑</div>
                            <span class="text-dyn-sm font-bold text-rose-300">紅燈停</span>
                        </div>
                        <div class="flex flex-col items-center gap-2">
                            <div id="light-yellow" class="w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-amber-950 border-4 border-amber-900 flex items-center justify-center text-4xl opacity-35 transition-all">⚠️</div>
                            <span class="text-dyn-sm font-bold text-amber-300">黃燈等</span>
                        </div>
                        <div class="flex flex-col items-center gap-2">
                            <div id="light-green" class="w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-emerald-950 border-4 border-emerald-900 flex items-center justify-center text-4xl opacity-35 transition-all">🚶</div>
                            <span class="text-dyn-sm font-bold text-emerald-300">綠燈行</span>
                        </div>
                    </div>

                    <!-- 狀態提示文字 -->
                    <div id="tf-status-box" class="mb-6 p-5 rounded-2xl bg-[#0B132B]/90 border-2 border-[#00F5D4]/40 text-dyn-xl font-black text-[#F8F9FA] min-h-[82px] flex items-center justify-center">
                        請按下下方大按鈕開始 5 回合過馬路測驗
                    </div>

                    <!-- 超大互動按鈕 -->
                    <button id="tf-action-btn" class="btn-elder w-full py-6 rounded-3xl bg-gradient-to-r from-[#00F5D4] to-cyan-400 text-[#0B132B] font-black text-dyn-2xl tracking-wider">
                        🚦 開始過馬路測驗
                    </button>
                </div>
            `;

            const lightRed = document.getElementById('light-red');
            const lightYellow = document.getElementById('light-yellow');
            const lightGreen = document.getElementById('light-green');
            const statusBox = document.getElementById('tf-status-box');
            const actionBtn = document.getElementById('tf-action-btn');

            function resetLights() {
                lightRed.className = "w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-red-950 border-4 border-red-900 flex items-center justify-center text-4xl opacity-35 transition-all";
                lightYellow.className = "w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-amber-950 border-4 border-amber-900 flex items-center justify-center text-4xl opacity-35 transition-all";
                lightGreen.className = "w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-emerald-950 border-4 border-emerald-900 flex items-center justify-center text-4xl opacity-35 transition-all";
            }

            function startRound() {
                clearAllTimers();
                round++;
                document.getElementById('tf-round').textContent = round;
                state = 'waiting';
                resetLights();

                // 先亮紅燈
                lightRed.className = "w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-red-500 border-4 border-white flex items-center justify-center text-5xl shadow-[0_0_35px_#ef4444]";
                statusBox.innerHTML = `<span class="text-rose-400">🛑 紅燈停！請耐心等候綠燈...</span>`;
                actionBtn.className = "btn-elder w-full py-6 rounded-3xl bg-[#1C2541] border-2 border-slate-500 text-slate-200 font-black text-dyn-2xl";
                actionBtn.textContent = "✋ 紅燈停（請勿點擊）";

                const redDuration = 1400 + Math.random() * 1600;
                registerTimeout(() => {
                    // 切換黃燈預備
                    resetLights();
                    lightYellow.className = "w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-[#FFB703] border-4 border-white flex items-center justify-center text-5xl shadow-[0_0_35px_#FFB703]";
                    statusBox.innerHTML = `<span class="text-[#FFB703]">⚠️ 黃燈等一下！準備好囉...</span>`;
                    actionBtn.textContent = "⏳ 黃燈等一下...";

                    const yellowDuration = 900 + Math.random() * 800;
                    registerTimeout(() => {
                        // 綠燈亮起
                        resetLights();
                        lightGreen.className = "w-20 h-20 sm:w-28 sm:h-28 rounded-full bg-[#00F5D4] border-4 border-white flex items-center justify-center text-5xl shadow-[0_0_45px_#00F5D4] scale-105";
                        statusBox.innerHTML = `<span class="text-[#00F5D4]">🟢 綠燈行！快按下「過馬路！」</span>`;
                        actionBtn.className = "btn-elder w-full py-6 rounded-3xl bg-gradient-to-r from-[#00F5D4] to-emerald-400 text-[#0B132B] font-black text-dyn-2xl";
                        actionBtn.textContent = "🚶 過馬路！點我！";
                        state = 'green';
                        greenStartTime = performance.now();
                        SoundFX.click();
                    }, yellowDuration);
                }, redDuration);
            }

            actionBtn.onclick = () => {
                if (state === 'idle') {
                    SoundFX.click();
                    round = 0;
                    reactionTimes = [];
                    startRound();
                } else if (state === 'waiting') {
                    clearAllTimers();
                    SoundFX.gentleWrong();
                    round--;
                    state = 'idle';
                    statusBox.innerHTML = `<span class="text-[#FFB703]">現在還是紅燈或黃燈喔！安全第一，等綠燈亮起再按！</span>`;
                    actionBtn.className = "btn-elder w-full py-6 rounded-3xl bg-[#FFB703] text-[#0B132B] font-black text-dyn-2xl";
                    actionBtn.textContent = "🔄 重新進行本回合";
                    xiaozhiSay("現在還沒變綠燈喔！安全第一，等綠燈亮起再按下過馬路！");
                } else if (state === 'green') {
                    const elapsed = Math.round(performance.now() - greenStartTime);
                    reactionTimes.push(elapsed);
                    SoundFX.correct();
                    state = 'between';

                    if (round < maxRounds) {
                        statusBox.innerHTML = `<span class="text-[#00F5D4]">太棒了！反應時間：${elapsed} 毫秒！準備下一回合...</span>`;
                        actionBtn.textContent = "請稍候...";
                        registerTimeout(startRound, 1300);
                    } else {
                        const avg = Math.round(reactionTimes.reduce((a, b) => a + b, 0) / reactionTimes.length);
                        SoundFX.win();
                        updateDashboard('reaction', 8, 5);
                        statusBox.innerHTML = `
                            <div class="text-center">
                                <div class="text-[#FFB703] text-dyn-2xl mb-1">🎉 5 回合全數通過！平均反應：${avg} 毫秒</div>
                                <div class="text-dyn-base text-[#00F5D4]">反應敏捷度 +8 分、獲得 5 顆太空星星！</div>
                            </div>
                        `;
                        actionBtn.className = "btn-elder w-full py-6 rounded-3xl bg-gradient-to-r from-[#00F5D4] to-cyan-400 text-[#0B132B] font-black text-dyn-2xl";
                        actionBtn.textContent = "🔄 再測驗一次";
                        state = 'idle';
                        xiaozhiSay(`恭喜您在杰瑜的太空島完成 5 回合過馬路測驗！平均反應時間 ${avg} 毫秒，既安全又敏捷！`);
                    }
                }
            };

            xiaozhiSay("紅綠燈安全過馬路開始囉！請按下方按鈕，看到綠燈亮起時就立刻按下「過馬路！」");
        }

        /* =========================================================
           遊戲 3：傳統市場算數買菜 (5 題總金額計算)
           ========================================================= */
        function initMarketGame() {
            document.getElementById('stage-icon').textContent = '🥬';
            document.getElementById('stage-title').textContent = '傳統市場算數買菜';
            document.getElementById('stage-subtitle').textContent = '算算看在菜市場買了這兩樣食材，總共需要多少元？（共 5 題）';

            const goods = [
                { icon: '🥬', name: '高麗菜', price: 45 },
                { icon: '🥚', name: '一盒雞蛋', price: 60 },
                { icon: '🍎', name: '富士蘋果', price: 35 },
                { icon: '🐟', name: '新鮮鱸魚', price: 85 },
                { icon: '🍌', name: '旗山香蕉', price: 40 },
                { icon: '🥕', name: '紅蘿蔔', price: 25 },
                { icon: '🍄', name: '鮮香菇', price: 50 }
            ];

            let questionCount = 0;
            const totalQuestions = 5;
            let correctCount = 0;

            function nextQuestion() {
                questionCount++;
                if (questionCount > totalQuestions) {
                    SoundFX.win();
                    updateDashboard('logic', 8, 5);
                    document.getElementById('game-content').innerHTML = `
                        <div class="max-w-xl mx-auto text-center p-8 rounded-3xl bg-[#0B132B]/90 border-2 border-[#FFB703]">
                            <div class="text-6xl mb-4">🧺⭐</div>
                            <h3 class="text-dyn-2xl font-black text-[#FFB703] mb-2">買菜算數大成功！</h3>
                            <p class="text-dyn-lg text-[#F8F9FA] mb-6">您答對了 ${correctCount} / ${totalQuestions} 題，邏輯專注力 +8 分、獲得 5 顆太空星星！</p>
                            <button onclick="launchGame('market')" class="btn-elder px-8 py-4 rounded-2xl bg-[#FFB703] text-[#0B132B] font-black text-dyn-xl">再逛一次菜市場 🔄</button>
                        </div>
                    `;
                    xiaozhiSay(`買菜任務全部完成！您在杰瑜的太空島展現了超強的心算實力！`);
                    return;
                }

                const shuffled = [...goods].sort(() => Math.random() - 0.5);
                const item1 = shuffled[0];
                const item2 = shuffled[1];
                const totalCost = item1.price + item2.price;

                const wrong1 = totalCost + 10;
                const wrong2 = Math.max(15, totalCost - 10);
                const options = [totalCost, wrong1, wrong2].sort(() => Math.random() - 0.5);

                const questionSpeech = `第 ${questionCount} 題：買了${item1.name} ${item1.price} 元，加上${item2.name} ${item2.price} 元，請問總共需要多少元呢？`;

                document.getElementById('game-content').innerHTML = `
                    <div class="max-w-3xl mx-auto">
                        <div class="flex flex-wrap justify-between items-center gap-3 mb-5">
                            <span class="px-4 py-1.5 rounded-full bg-[#FFB703]/20 border border-[#FFB703] text-[#FFB703] font-black text-dyn-base">第 ${questionCount} / ${totalQuestions} 題</span>
                            <button id="mkt-read-btn" class="btn-elder px-5 py-2.5 rounded-2xl bg-[#00F5D4] text-[#0B132B] font-black text-dyn-base flex items-center gap-2">
                                🗣️ 語音唸題目
                            </button>
                        </div>

                        <!-- 購物明細 -->
                        <div class="bg-[#0B132B]/90 border-2 border-[#FFB703]/50 rounded-3xl p-6 mb-6">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-center">
                                <div class="flex items-center gap-4 bg-[#1C2541] p-5 rounded-2xl border border-[#00F5D4]/30">
                                    <span class="text-5xl">${item1.icon}</span>
                                    <div>
                                        <div class="text-dyn-lg font-bold text-[#F8F9FA]">${item1.name}</div>
                                        <div class="text-dyn-2xl font-black text-[#FFB703]">${item1.price} 元</div>
                                    </div>
                                </div>
                                <div class="flex items-center gap-4 bg-[#1C2541] p-5 rounded-2xl border border-[#00F5D4]/30">
                                    <span class="text-5xl">${item2.icon}</span>
                                    <div>
                                        <div class="text-dyn-lg font-bold text-[#F8F9FA]">${item2.name}</div>
                                        <div class="text-dyn-2xl font-black text-[#FFB703]">${item2.price} 元</div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="text-center text-dyn-xl font-black text-[#00F5D4] mb-5">
                            請問 ${item1.price} 元 ＋ ${item2.price} 元，總共是多少元？
                        </div>

                        <!-- 三個超大選項按鈕 -->
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            ${options.map(opt => `
                                <button onclick="window._checkMarketAns(${opt}, ${totalCost}, this)" class="btn-elder py-6 rounded-3xl bg-[#1C2541] hover:bg-[#FFB703] hover:text-[#0B132B] border-2 border-[#FFB703] text-[#F8F9FA] font-black text-dyn-2xl">
                                    ${opt} 元
                                </button>
                            `).join('')}
                        </div>
                    </div>
                `;

                document.getElementById('mkt-read-btn').onclick = () => {
                    SoundFX.click();
                    speakText(questionSpeech);
                };

                xiaozhiSay(questionSpeech, true);
            }

            window._checkMarketAns = function(selected, correct, btnEl) {
                if (selected === correct) {
                    SoundFX.correct();
                    correctCount++;
                    btnEl.className = "btn-elder py-6 rounded-3xl bg-[#00F5D4] border-2 border-white text-[#0B132B] font-black text-dyn-2xl";
                    xiaozhiSay(`答對了！總共就是 ${correct} 元，算得又快又準！`);
                    registerTimeout(nextQuestion, 1300);
                } else {
                    SoundFX.gentleWrong();
                    btnEl.className = "btn-elder py-6 rounded-3xl bg-rose-950 border-2 border-rose-500 text-rose-300 font-black text-dyn-2xl opacity-70";
                    xiaozhiSay(`差一點點喔！把兩個價錢加起來再算算看！`);
                }
            };

            nextQuestion();
        }

        /* =========================================================
           遊戲 4：色彩腦力大考驗 (Stroop 5 回合)
           ========================================================= */
        function initStroopGame() {
            document.getElementById('stage-icon').textContent = '🎨';
            document.getElementById('stage-title').textContent = '色彩腦力大考驗';
            document.getElementById('stage-subtitle').textContent = '不要被字義騙了！請點選文字「實際顯示的字體顏色」！（共 5 回合）';

            const colorPool = [
                { name: '紅色', hex: '#FF4D6D', btnBg: 'bg-rose-500 text-white' },
                { name: '藍色', hex: '#38BDF8', btnBg: 'bg-sky-400 text-[#0B132B]' },
                { name: '綠色', hex: '#00F5D4', btnBg: 'bg-[#00F5D4] text-[#0B132B]' },
                { name: '黃色', hex: '#FFB703', btnBg: 'bg-[#FFB703] text-[#0B132B]' }
            ];

            let round = 0;
            const totalRounds = 5;
            let score = 0;

            function renderRound() {
                round++;
                if (round > totalRounds) {
                    SoundFX.win();
                    updateDashboard('logic', 8, 5);
                    document.getElementById('game-content').innerHTML = `
                        <div class="max-w-xl mx-auto text-center p-8 rounded-3xl bg-[#0B132B]/90 border-2 border-[#00F5D4]">
                            <div class="text-6xl mb-4">🧠✨</div>
                            <h3 class="text-dyn-2xl font-black text-[#00F5D4] mb-2">色彩專注力挑戰完成！</h3>
                            <p class="text-dyn-lg text-[#F8F9FA] mb-6">您成功答對了 ${score} / ${totalRounds} 題，邏輯專注力 +8 分、獲得 5 顆太空星星！</p>
                            <button onclick="launchGame('stroop')" class="btn-elder px-8 py-4 rounded-2xl bg-[#00F5D4] text-[#0B132B] font-black text-dyn-xl">再挑戰一次 🔄</button>
                        </div>
                    `;
                    xiaozhiSay("太佩服您的專注力了！在杰瑜的太空島完全沒有被文字干擾，大腦非常靈活！");
                    return;
                }

                const wordItem = colorPool[Math.floor(Math.random() * colorPool.length)];
                const otherColors = colorPool.filter(c => c.name !== wordItem.name);
                const inkItem = otherColors[Math.floor(Math.random() * otherColors.length)];

                document.getElementById('game-content').innerHTML = `
                    <div class="max-w-2xl mx-auto text-center">
                        <div class="mb-4">
                            <span class="px-5 py-1.5 rounded-full bg-[#1C2541] border border-[#00F5D4] text-[#00F5D4] font-black text-dyn-base">第 ${round} / ${totalRounds} 回合</span>
                        </div>

                        <div class="p-8 sm:p-10 rounded-3xl bg-[#070C1D] border-2 border-[#FFB703]/60 mb-6 shadow-inner">
                            <p class="text-dyn-base text-slate-300 mb-3">請問下面這個字的「字體顏色」是什麼顏色？</p>
                            <div class="text-6xl sm:text-7xl font-black tracking-widest select-none" style="color: ${inkItem.hex}; text-shadow: 0 0 24px ${inkItem.hex}66;">
                                ${wordItem.name}
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-4">
                            ${colorPool.map(c => `
                                <button onclick="window._checkStroop('${c.name}', '${inkItem.name}')" class="btn-elder py-5 rounded-2xl ${c.btnBg} font-black text-dyn-xl border-2 border-white/40">
                                    ${c.name}
                                </button>
                            `).join('')}
                        </div>
                    </div>
                `;
            }

            window._checkStroop = function(chosen, actualColor) {
                if (chosen === actualColor) {
                    SoundFX.correct();
                    score++;
                    xiaozhiSay(`答對了！實際字體顏色就是${actualColor}！`, true);
                    renderRound();
                } else {
                    SoundFX.gentleWrong();
                    xiaozhiSay(`再看仔細一點喔！不要管字怎麼唸，看它的「字體顏色」是哪一種？`);
                }
            };

            xiaozhiSay("色彩腦力大考驗開始！請點選文字「實際顯示的顏色」按鈕！");
            renderRound();
        }

        /* =========================================================
           遊戲 5：歡樂氣球拍拍樂 (3x3 九宮格打氣球，限時 30 秒)
           ========================================================= */
        function initBalloonGame() {
            document.getElementById('stage-icon').textContent = '🎈';
            document.getElementById('stage-title').textContent = '歡樂氣球拍拍樂';
            document.getElementById('stage-subtitle').textContent = '3x3 九宮格太空氣球陣！在 30 秒內點擊冒出的氣球與太空寶石！';

            let timeLeft = 30;
            let score = 0;
            let combo = 0;
            let isPlaying = true;
            let activeCell = -1;

            const container = document.getElementById('game-content');
            container.innerHTML = `
                <div class="max-w-2xl mx-auto">
                    <div class="flex flex-wrap items-center justify-between gap-4 mb-5 bg-[#0B132B]/90 p-4 rounded-2xl border-2 border-[#00F5D4]/50">
                        <div class="text-dyn-lg font-black text-[#FFB703]">⏱️ 剩餘：<span id="bln-time">30</span> 秒</div>
                        <div class="text-dyn-lg font-black text-[#00F5D4]">🎯 得分：<span id="bln-score">0</span> 分</div>
                        <div class="text-dyn-lg font-black text-rose-300">🔥 連擊：<span id="bln-combo">0</span></div>
                    </div>

                    <!-- 3x3 九宮格氣球舞台 -->
                    <div id="balloon-grid" class="grid grid-cols-3 gap-3 sm:gap-4 max-w-lg mx-auto">
                        ${Array.from({ length: 9 }, (_, i) => `
                            <button id="bln-cell-${i}" onclick="window._tapBalloonCell(${i})" class="btn-elder h-28 sm:h-32 rounded-3xl bg-[#0B132B] border-2 border-[#1C2541] flex flex-col items-center justify-center text-4xl sm:text-5xl">
                                <span class="opacity-20 text-2xl">✦</span>
                            </button>
                        `).join('')}
                    </div>
                </div>
            `;

            const targets = [
                { icon: '🎈', label: '+10', pts: 10, style: 'bg-rose-500/30 border-rose-400' },
                { icon: '🎈', label: '+10', pts: 10, style: 'bg-sky-500/30 border-sky-400' },
                { icon: '💎', label: '+20', pts: 20, style: 'bg-[#00F5D4]/30 border-[#00F5D4]' },
                { icon: '⭐', label: '+30', pts: 30, style: 'bg-[#FFB703]/35 border-[#FFB703]' }
            ];

            let currentTargetObj = null;

            function popUpNext() {
                if (!isPlaying) return;
                // 清空上一格
                if (activeCell !== -1) {
                    const prev = document.getElementById(`bln-cell-${activeCell}`);
                    if (prev) {
                        prev.className = "btn-elder h-28 sm:h-32 rounded-3xl bg-[#0B132B] border-2 border-[#1C2541] flex flex-col items-center justify-center text-4xl sm:text-5xl";
                        prev.innerHTML = `<span class="opacity-20 text-2xl">✦</span>`;
                    }
                }

                // 選一個新格子
                let nextIdx = Math.floor(Math.random() * 9);
                if (nextIdx === activeCell) nextIdx = (nextIdx + 1) % 9;
                activeCell = nextIdx;

                currentTargetObj = targets[Math.floor(Math.random() * targets.length)];
                const cell = document.getElementById(`bln-cell-${activeCell}`);
                if (cell) {
                    cell.className = `btn-elder h-28 sm:h-32 rounded-3xl ${currentTargetObj.style} border-4 flex flex-col items-center justify-center shadow-lg`;
                    cell.innerHTML = `
                        <span class="balloon-pop-target text-5xl sm:text-6xl">${currentTargetObj.icon}</span>
                        <span class="text-dyn-sm font-black text-[#F8F9FA]">${currentTargetObj.label}</span>
                    `;
                }
            }

            window._tapBalloonCell = function(idx) {
                if (!isPlaying) return;
                if (idx === activeCell && currentTargetObj) {
                    SoundFX.pop();
                    combo++;
                    const bonus = combo >= 5 ? 5 : 0;
                    score += currentTargetObj.pts + bonus;
                    document.getElementById('bln-score').textContent = score;
                    document.getElementById('bln-combo').textContent = combo;
                    activeCell = -1;

                    const cell = document.getElementById(`bln-cell-${idx}`);
                    cell.className = "btn-elder h-28 sm:h-32 rounded-3xl bg-emerald-500/30 border-2 border-[#00F5D4] flex flex-col items-center justify-center";
                    cell.innerHTML = `<span class="text-4xl">💥</span><span class="text-dyn-sm font-black text-[#00F5D4]">好球！</span>`;

                    registerTimeout(popUpNext, 220);
                } else {
                    combo = 0;
                    document.getElementById('bln-combo').textContent = 0;
                }
            };

            popUpNext();
            registerInterval(() => {
                if (isPlaying) popUpNext();
            }, 1350);

            registerInterval(() => {
                timeLeft--;
                const tEl = document.getElementById('bln-time');
                if (tEl) tEl.textContent = timeLeft;

                if (timeLeft <= 0) {
                    isPlaying = false;
                    clearAllTimers();
                    SoundFX.win();
                    updateDashboard('reaction', 8, 5);
                    document.getElementById('game-content').innerHTML = `
                        <div class="max-w-xl mx-auto text-center p-8 rounded-3xl bg-[#0B132B]/95 border-2 border-[#FFB703]">
                            <div class="text-6xl mb-4">🎊🎈</div>
                            <h3 class="text-dyn-2xl font-black text-[#FFB703] mb-2">30 秒挑戰結束！</h3>
                            <p class="text-dyn-xl text-[#F8F9FA] mb-6">您在杰瑜的太空島獲得 <span class="text-[#00F5D4] font-black">${score}</span> 分！反應敏捷度 +8 分、獲得 5 顆太空星星！</p>
                            <button onclick="launchGame('balloon')" class="btn-elder px-8 py-4 rounded-2xl bg-[#00F5D4] text-[#0B132B] font-black text-dyn-xl">再拍一局 🎈</button>
                        </div>
                    `;
                    xiaozhiSay(`時間到！您在氣球拍拍樂獲得 ${score} 分，手眼協調非常靈活喔！`);
                }
            }, 1000);

            xiaozhiSay("歡樂氣球拍拍樂開始囉！快點擊九宮格裡冒出來的氣球與太空寶石！");
        }

        /* =========================================================
           遊戲 6：幸運數字賓果盤 (抽號碼 + 語音報號 + 連成一線)
           ========================================================= */
        function initBingoGame() {
            document.getElementById('stage-icon').textContent = '🔢';
            document.getElementById('stage-title').textContent = '幸運數字賓果盤';
            document.getElementById('stage-subtitle').textContent = '點擊「抽號碼」聽小智報號，點選盤面上相同的數字，連成一條線就過關！';

            // 3x3 賓果盤 (1~15 隨機選 9 個)
            const pool = Array.from({ length: 15 }, (_, i) => i + 1).sort(() => Math.random() - 0.5);
            const boardNumbers = pool.slice(0, 9);
            const marked = Array(9).fill(false);
            let callQueue = [...boardNumbers].sort(() => Math.random() - 0.5);
            let currentDrawn = null;
            let gameOver = false;

            const winLines = [
                [0, 1, 2], [3, 4, 5], [6, 7, 8], // 橫線
                [0, 3, 6], [1, 4, 7], [2, 5, 8], // 直線
                [0, 4, 8], [2, 4, 6]             // 斜線
            ];

            function renderBingo() {
                document.getElementById('game-content').innerHTML = `
                    <div class="max-w-xl mx-auto text-center">
                        <!-- 抽號碼控制區 -->
                        <div class="mb-6 p-5 rounded-3xl bg-[#0B132B]/90 border-2 border-[#00F5D4] flex flex-col sm:flex-row items-center justify-between gap-4">
                            <div class="flex items-center gap-4">
                                <div id="bingo-ball" class="w-20 h-20 rounded-full bg-gradient-to-b from-[#FFB703] to-amber-600 border-4 border-white text-[#0B132B] font-black text-4xl flex items-center justify-center shadow-lg">
                                    ?
                                </div>
                                <div class="text-left">
                                    <div class="text-dyn-base font-black text-[#00F5D4]">目前抽出的幸運號碼</div>
                                    <div id="bingo-hint-msg" class="text-dyn-sm text-slate-300">請按右方「抽號碼」按鈕開始</div>
                                </div>
                            </div>

                            <button id="btn-draw-bingo" onclick="window._drawBingoNumber()" class="btn-elder w-full sm:w-auto px-6 py-4 rounded-2xl bg-[#00F5D4] hover:bg-teal-300 text-[#0B132B] font-black text-dyn-lg">
                                🎱 抽號碼
                            </button>
                        </div>

                        <!-- 3x3 賓果大按鈕盤面 -->
                        <div class="grid grid-cols-3 gap-4 max-w-md mx-auto">
                            ${boardNumbers.map((num, idx) => `
                                <button id="bingo-cell-${idx}" onclick="window._clickBingoCell(${idx})" class="btn-elder h-24 sm:h-28 rounded-2xl bg-[#1C2541] hover:bg-slate-700 border-2 border-[#00F5D4]/60 text-[#F8F9FA] font-black text-dyn-3xl flex items-center justify-center">
                                    ${num}
                                </button>
                            `).join('')}
                        </div>
                    </div>
                `;
                xiaozhiSay("歡迎來到杰瑜的太空島「幸運數字賓果盤」！請按「抽號碼」按鈕，聽小智為您報號！");
            }

            window._drawBingoNumber = function() {
                if (gameOver) return;
                SoundFX.click();

                // 若目前抽出的號碼還沒被點選，提醒長輩先點選盤面上的號碼
                if (currentDrawn !== null) {
                    const unclickedIdx = boardNumbers.findIndex((n, i) => n === currentDrawn && !marked[i]);
                    if (unclickedIdx !== -1) {
                        xiaozhiSay(`號碼「${currentDrawn}」已經抽出來囉，請在下方賓果盤點選「${currentDrawn}」吧！`);
                        return;
                    }
                }

                if (callQueue.length === 0) return;
                currentDrawn = callQueue.shift();
                document.getElementById('bingo-ball').textContent = currentDrawn;
                document.getElementById('bingo-hint-msg').textContent = `請在下方盤面點選「${currentDrawn}」`;
                xiaozhiSay(`抽出的幸運號碼是「${currentDrawn}」號！請在賓果盤上找找看！`);
            };

            window._clickBingoCell = function(idx) {
                if (gameOver || marked[idx]) return;

                if (currentDrawn === null) {
                    SoundFX.gentleWrong();
                    xiaozhiSay("請先按上方的「抽號碼」按鈕，小智會幫您抽出幸運數字喔！");
                    return;
                }

                if (boardNumbers[idx] === currentDrawn) {
                    SoundFX.correct();
                    marked[idx] = true;
                    currentDrawn = null;
                    const cell = document.getElementById(`bingo-cell-${idx}`);
                    cell.className = "btn-elder h-24 sm:h-28 rounded-2xl bg-gradient-to-br from-[#00F5D4] to-emerald-400 border-4 border-white text-[#0B132B] font-black text-dyn-3xl flex items-center justify-center shadow-[0_0_22px_#00F5D4]";
                    cell.innerHTML = `⭐ ${boardNumbers[idx]}`;

                    const wonLine = winLines.find(line => line.every(i => marked[i]));
                    if (wonLine) {
                        gameOver = true;
                        SoundFX.win();
                        updateDashboard('memory', 8, 5);
                        wonLine.forEach(i => {
                            document.getElementById(`bingo-cell-${i}`).classList.add('animate-bounce');
                        });
                        document.getElementById('bingo-hint-msg').textContent = "賓果連成一線！恭喜過關！";
                        xiaozhiSay("賓果！恭喜您在杰瑜的太空島連成一條線過關了，眼力與記憶力真是一流！");
                        registerTimeout(() => {
                            document.getElementById('game-content').insertAdjacentHTML('afterbegin', `
                                <div class="max-w-xl mx-auto mb-6 p-6 rounded-3xl bg-emerald-950/95 border-2 border-[#FFB703] text-center">
                                    <div class="text-4xl mb-2">🎊 賓果！連成一線！</div>
                                    <p class="text-dyn-lg text-[#F8F9FA] mb-4">記憶力 +8 分、獲得 5 顆太空星星！</p>
                                    <button onclick="launchGame('bingo')" class="btn-elder px-8 py-3.5 rounded-2xl bg-[#FFB703] text-[#0B132B] font-black text-dyn-lg">再玩一盤 🔄</button>
                                </div>
                            `);
                        }, 450);
                        return;
                    }

                    document.getElementById('bingo-hint-msg').textContent = "答對了！請繼續按「抽號碼」";
                    xiaozhiSay(`太棒了！成功蓋章！請再按一次「抽號碼」抽下一個數字！`);
                } else {
                    SoundFX.gentleWrong();
                    xiaozhiSay(`這個是 ${boardNumbers[idx]} 號喔，我們要找的是剛剛抽出的「${currentDrawn}」號！`);
                }
            };

            renderBingo();
        }

        /* =========================================================
           7. GitHub 部署與整合中心功能 (chrisw516jn-sketch)
           ========================================================= */
        function openGithubModal() {
            SoundFX.click();
            const modal = document.getElementById('github-modal');
            modal.classList.remove('hidden');
            switchGithubTab('download');
            xiaozhiSay("已為您開啟「杰瑜的太空島」GitHub 部署中心！您可以一鍵下載 index.html，或直接透過 API 推送到 chrisw516jn-sketch 的帳號喔！");
        }

        function closeGithubModal() {
            SoundFX.click();
            document.getElementById('github-modal').classList.add('hidden');
        }

        function switchGithubTab(tabName) {
            SoundFX.click();
            const tabs = ['download', 'api', 'cli'];
            tabs.forEach(t => {
                const btn = document.getElementById(`gh-tab-btn-${t}`);
                const panel = document.getElementById(`gh-panel-${t}`);
                if (t === tabName) {
                    btn.className = "btn-elder px-4 py-3.5 rounded-2xl bg-[#00F5D4] text-[#0B132B] font-black text-dyn-base flex items-center justify-center gap-2";
                    panel.classList.remove('hidden');
                } else {
                    btn.className = "btn-elder px-4 py-3.5 rounded-2xl bg-[#1C2541] border-2 border-[#00F5D4]/40 text-[#F8F9FA] font-black text-dyn-base flex items-center justify-center gap-2";
                    panel.classList.add('hidden');
                }
            });
        }

        // 產生乾淨可獨立運作的完整 HTML 原始碼
        function buildCleanStandaloneHtml() {
            const docClone = document.documentElement.cloneNode(true);
            // 確保匯出檔案時彈窗保持關閉狀態、遊戲舞台回到預設大廳
            const modalClone = docClone.querySelector('#github-modal');
            if (modalClone) modalClone.classList.add('hidden');
            const lobbyClone = docClone.querySelector('#lobby-view');
            if (lobbyClone) lobbyClone.classList.remove('hidden');
            const stageClone = docClone.querySelector('#game-stage');
            if (stageClone) stageClone.classList.add('hidden');
            return '<!DOCTYPE html>\n' + docClone.outerHTML;
        }

        function downloadStandaloneHtml() {
            SoundFX.correct();
            const htmlContent = buildCleanStandaloneHtml();
            const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const link = document.createElement('a');
            link.href = url;
            link.download = 'index.html';
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);
            xiaozhiSay("太棒了！已經為您下載完整的 index.html 檔案，接著就能上傳到 GitHub 囉！");
        }

        function copyGitCommands() {
            SoundFX.correct();
            const repoName = (document.getElementById('gh-repo-input')?.value || 'jieyu-space-island-game-hub').trim();
            const ownerName = (document.getElementById('gh-owner-input')?.value || 'chrisw516jn-sketch').trim();
            const codeEl = document.getElementById('gh-cli-code');
            codeEl.textContent = `git init
git add index.html
git commit -m "Deploy 杰瑜的太空島 - AI 智慧樂齡賦能遊戲中心"
git branch -M main
git remote add origin https://github.com/${ownerName}/${repoName}.git
git push -u origin main`;

            const tempTextarea = document.createElement('textarea');
            tempTextarea.value = codeEl.textContent;
            tempTextarea.style.position = 'fixed';
            tempTextarea.style.opacity = '0';
            document.body.appendChild(tempTextarea);
            tempTextarea.select();
            try {
                document.execCommand('copy');
                const fb = document.getElementById('gh-copy-feedback');
                fb.classList.remove('hidden');
                registerTimeout(() => fb.classList.add('hidden'), 3500);
                xiaozhiSay("Git 終端機指令已經幫您複製好囉！");
            } catch (err) {}
            document.body.removeChild(tempTextarea);
        }

        // UTF-8 安全轉 Base64 編碼
        function utf8ToBase64(str) {
            const bytes = new TextEncoder().encode(str);
            let binary = '';
            for (let i = 0; i < bytes.byteLength; i++) {
                binary += String.fromCharCode(bytes[i]);
            }
            return btoa(binary);
        }

        async function pushToGithubViaApi() {
            SoundFX.click();
            const owner = document.getElementById('gh-owner-input').value.trim() || 'chrisw516jn-sketch';
            const repo = document.getElementById('gh-repo-input').value.trim() || 'jieyu-space-island-game-hub';
            const branch = document.getElementById('gh-branch-input').value.trim() || 'main';
            const message = document.getElementById('gh-msg-input').value.trim() || 'Deploy 杰瑜的太空島 - AI 智慧樂齡賦能遊戲中心';
            const token = document.getElementById('gh-token-input').value.trim();

            const statusBox = document.getElementById('gh-api-status');
            const pushBtn = document.getElementById('gh-push-btn');

            if (!token) {
                SoundFX.gentleWrong();
                statusBox.className = "rounded-2xl p-4 border-2 border-rose-500 bg-rose-950/80 text-rose-200 text-dyn-base";
                statusBox.innerHTML = "⚠️ 請先貼上您的 <strong>GitHub Personal Access Token (PAT)</strong>（需勾選 <code>repo</code> 權限）再進行推送！";
                statusBox.classList.remove('hidden');
                return;
            }

            pushBtn.disabled = true;
            pushBtn.innerHTML = "<span>⏳</span> 正在連線 GitHub 建立儲存庫並推送檔案...";
            statusBox.className = "rounded-2xl p-4 border-2 border-[#00F5D4] bg-[#1C2541] text-[#00F5D4] text-dyn-base";
            statusBox.innerHTML = "🚀 正在檢查與建立儲存庫 <strong>" + owner + "/" + repo + "</strong>...";
            statusBox.classList.remove('hidden');

            const headers = {
                'Authorization': `Bearer ${token}`,
                'Accept': 'application/vnd.github+json',
                'Content-Type': 'application/json'
            };

            try {
                // 1. 檢查儲存庫是否存在，若不存在則自動建立
                const repoCheck = await fetch(`https://api.github.com/repos/${owner}/${repo}`, { headers });
                if (repoCheck.status === 404) {
                    const createRes = await fetch('https://api.github.com/user/repos', {
                        method: 'POST',
                        headers,
                        body: JSON.stringify({
                            name: repo,
                            description: '杰瑜的太空島 - AI 智慧樂齡賦能遊戲中心',
                            private: false,
                            auto_init: false
                        })
                    });
                    if (!createRes.ok) {
                        const errData = await createRes.json().catch(() => ({}));
                        throw new Error(errData.message || `建立儲存庫失敗 (${createRes.status})`);
                    }
                } else if (!repoCheck.ok) {
                    const errData = await repoCheck.json().catch(() => ({}));
                    throw new Error(errData.message || `驗證 GitHub 帳號失敗 (${repoCheck.status})`);
                }

                // 2. 檢查 index.html 是否已存在（若存在需帶入 sha 進行更新）
                let existingSha = null;
                const fileCheck = await fetch(`https://api.github.com/repos/${owner}/${repo}/contents/index.html?ref=${encodeURIComponent(branch)}`, { headers });
                if (fileCheck.ok) {
                    const fileJson = await fileCheck.json();
                    existingSha = fileJson.sha;
                }

                // 3. 推送 index.html 至儲存庫
                const cleanHtml = buildCleanStandaloneHtml();
                const putPayload = {
                    message,
                    content: utf8ToBase64(cleanHtml),
                    branch
                };
                if (existingSha) {
                    putPayload.sha = existingSha;
                }

                const putRes = await fetch(`https://api.github.com/repos/${owner}/${repo}/contents/index.html`, {
                    method: 'PUT',
                    headers,
                    body: JSON.stringify(putPayload)
                });

                if (!putRes.ok) {
                    const errData = await putRes.json().catch(() => ({}));
                    throw new Error(errData.message || `推送檔案失敗 (${putRes.status})`);
                }

                // 4. 嘗試自動啟用 GitHub Pages
                await fetch(`https://api.github.com/repos/${owner}/${repo}/pages`, {
                    method: 'POST',
                    headers,
                    body: JSON.stringify({
                        source: { branch, path: '/' }
                    })
                }).catch(() => {});

                const repoUrl = `https://github.com/${owner}/${repo}`;
                const pagesUrl = `https://${owner}.github.io/${repo}/`;

                SoundFX.win();
                statusBox.className = "rounded-2xl p-5 border-2 border-[#00F5D4] bg-emerald-950/90 text-[#F8F9FA] text-dyn-base space-y-2";
                statusBox.innerHTML = `
                    <div class="text-dyn-lg font-black text-[#00F5D4]">🎉 恭喜！「杰瑜的太空島」已成功推送至 GitHub！</div>
                    <div>📦 <strong>GitHub 儲存庫：</strong><a href="${repoUrl}" target="_blank" rel="noopener noreferrer" class="underline text-[#FFB703] break-all">${repoUrl}</a></div>
                    <div>🌐 <strong>GitHub Pages 網頁網址（約 1~2 分鐘生效）：</strong><br><a href="${pagesUrl}" target="_blank" rel="noopener noreferrer" class="underline text-[#00F5D4] font-bold break-all">${pagesUrl}</a></div>
                `;
                xiaozhiSay("太棒了！「杰瑜的太空島」已經成功發佈到您的 GitHub 帳號囉！");
            } catch (err) {
                SoundFX.gentleWrong();
                statusBox.className = "rounded-2xl p-4 border-2 border-rose-500 bg-rose-950/85 text-rose-200 text-dyn-base";
                statusBox.innerHTML = `❌ <strong>推送發生錯誤：</strong>${err.message}<br><span class="text-dyn-sm text-slate-300">請確認 Token 是否有效並具備 <code>repo</code> 權限，或改用「一鍵下載 index.html」手動上傳。</span>`;
            } finally {
                pushBtn.disabled = false;
                pushBtn.innerHTML = "<span>🚀</span> 一鍵推送並建立儲存庫";
            }
        }
    </script>

</body></html>
