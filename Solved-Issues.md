- waveform-playlist: To catch exception thrown by Safari when trying to load a .ogg file type it was necessary to introduce a small change at `node_modules/waveform-playlist/lib/track/loader/XHRLoader.js` in the following line:

>           decoderPromise.then(function (audioBuffer) {
>             resolve(audioBuffer);
>           }).catch(()=>{            
>             reject(Error('Track ' + _this2.src + ' failed to load'));
>           });

- waveform-playlist: To avoid a problem with AudioContext in Safari it was necessary to introduce a small change at `node_modules/waveform-playlist/lib/Playout.js` in line:
>      if(this.ac.createStereoPanner){
>         this.panner =this.ac.createStereoPanner();       
>       } else {
>         // Workaround for Safari
>         this.panner = this.ac.createPanner();        
>         this.panner.panningModel = 'HRTF';
>         this.panner.pan = {}
>         this.panner.pan.value = -1;      
>       }

- waveform-playlist: To allow manually deleting a single track from the playlist it was necessary to introduce a small change at `node_modules/waveform-playlist/lib/Playlist.js` in line:
>          key: 'clear',
>          value: function clear(trackPos) {
>               var _this11 = this;           
>               return this.stop().then(function () {
>                   var newArray = [] 
>                   if(trackPos || trackPos === 0){
>                       _this11.tracks.splice(trackPos, 1)
>                       newArray = _this11.tracks
>                   }     
>                  _this11.tracks = newArray;

- 