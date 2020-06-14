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

