```js
require.config({
    paths: {
        'three': 'https://cdnjs.cloudflare.com/ajax/libs/three.js/r117/three.min',
        'FBXLoader': 'https://cdn.jsdelivr.net/gh/mrdoob/three.js@r92/examples/js/loaders/FBXLoader'
    },
    shim: {
        'FBXLoader': {
            deps: ['three'],
            exports: 'FBXLoader'
        }
    }
});

define(['require'], function(require) {
    return {
        loadTHREE: function() {
            return new Promise((resolve) => {
                require(['three'], function(THREE) {
                    window.THREE = THREE; // Make THREE global for FBXLoader
                    resolve(THREE);
                });
            });
        },
        loadFBXLoader: function() {
            return new Promise((resolve) => {
                require(['FBXLoader'], function() {
                    resolve(new THREE.FBXLoader());
                });
            });
        }
    };
});

```