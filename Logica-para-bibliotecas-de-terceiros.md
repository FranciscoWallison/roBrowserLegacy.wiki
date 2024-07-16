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

require(['three'], function(THREE) {
    window.THREE = THREE; // Make THREE global for FBXLoader

    require(['FBXLoader'], function() {
        console.log('Three.js and FBXLoader loaded');
        
        var FBXLoader = new THREE.FBXLoader();
        
        console.log(THREE, FBXLoader);
    });
});
```