- To catch exception thrown by Safari when trying to load a .ogg file type it was necessary to introduce a small change at `node_modules/waveform-playlist/lib/track/loader/XHRLoader.js` in the following line:
` decoderPromise.then(function (audioBuffer) {`
       `resolve(audioBuffer);`
  `})**.catch(()=>{            **`
       `**reject(Error('Track ' + _this2.src + ' failed to load'));**`
  `**})**;`