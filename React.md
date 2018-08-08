This page shows how to get started with [React](https://reactjs.org) and videojs-wavesurfer using the [create-react-app](https://github.com/facebook/create-react-app).

## Installation

Create an example application called `audio-app`:

```
npx create-react-app audio-app
```

Install videojs-wavesurfer:

```
cd audio-app
npm install --save videojs-wavesurfer
```

## Application

Edit `src/index.js`:

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import registerServiceWorker from './registerServiceWorker';

const videoJsOptions = {
    controls: true,
    width: 600,
    height: 300,
    fluid: false,
    plugins: {
        wavesurfer: {
            src: '../media/hal.wav',
            msDisplayMax: 10,
            debug: true,
            waveColor: 'white',
            progressColor: 'black',
            cursorColor: 'black',
            hideScrollbar: true
        }
    }
};

ReactDOM.render(<App { ...videoJsOptions }/>, document.getElementById('root'));
registerServiceWorker();
```

Edit `src/App.js`:

```javascript
/* eslint-disable */
import React, { Component } from 'react';

import './App.css';
import 'video.js/dist/video-js.css';
import 'videojs-wavesurfer/dist/css/videojs.wavesurfer.css';

import videojs from 'video.js';
import WaveSurfer from 'wavesurfer.js';

/*
// the following import is only needed when you're using 
// the microphone plugin     
import MicrophonePlugin from 'wavesurfer.js/dist/plugin/wavesurfer.microphone.js';
WaveSurfer.microphone = MicrophonePlugin;
*/

// register videojs-wavesurfer plugin with this import
import Wavesurfer from 'videojs-wavesurfer/dist/videojs.wavesurfer.js';

// register videojs-wavesurfer plugin with this import
import Wavesurfer from 'videojs-wavesurfer/dist/videojs.wavesurfer.js';

class App extends Component {
    componentDidMount() {
        // instantiate Video.js
        this.player = videojs(this.audioNode, this.props, () => {
            // print version information at startup
            var version_info = 'Using video.js ' + videojs.VERSION +
                ' with videojs-wavesurfer ' + videojs.getPluginVersion('wavesurfer');
            videojs.log(version_info);
        });

        this.player.on('waveReady', (event) => {
            console.log('waveform: ready!');
        });

        this.player.on('playbackFinish', (event) => {
            console.log('playback finished.');
        });

        // error handling
        this.player.on('error', (error) => {
            console.warn(error);
        });
    }

    // destroy player on unmount
    componentWillUnmount() {
        if (this.player) {
            this.player.dispose();
        }
    }
    render() {
        return (
        <div data-vjs-player>
            <audio id="myAudio" ref={node => this.audioNode = node} className="video-js vjs-default-skin"></audio>
        </div>
        );
    }
}

export default App;
```

Add this to `src/index.css`:

```css
/* change player background color */
#myAudio {
  background-color: #ACB2F2;
}
```

## Webpack configuration

Eject the app (once):

```
npm run eject
```

Now adjust the webpack config: edit `config/webpack.config.dev.js`:

- add the following to the `plugins` array at the bottom of the file:

```javascript
new webpack.ProvidePlugin({
      videojs: 'video.js/dist/video.cjs.js'
}),
```
- the `alias` section should look like this:

```javascript
alias: {
    videojs: 'video.js',
    WaveSurfer: 'wavesurfer.js',

    // Support React Native Web
    // https://www.smashingmagazine.com/2016/08/a-glimpse-into-the-future-with-react-native-for-web/
    'react-native': 'react-native-web',
},
```

## Run

Download the [example hal.wav](https://github.com/collab-project/videojs-wavesurfer/raw/master/examples/media/hal.wav) and place it in the `public` directory (`/tmp/audio-app/public/` in this case).

Now run `npm start` and visit http://localhost:3000 to try the example application.