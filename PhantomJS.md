**PhantomJS** is a web browser that can be controlled from command line, it is based on WebKit.

Purpose:
* headless website testing
* screen capture
* page automation
* network monitoring


Browser | Engine (2017-01-04)
------- | ------
Safari | WebKit
Firefox | Gecko
Google Chrome | Blink
Internet Explorer | Trident
Microsoft Edge | EdgeHTML

## Installation
via npm:
```bash
npm install -g phantomjs
```

## Error Handling
```js
// your error handler
phantom.onerror = function(msg, trace) {
  var msgStack = ['PHANTOM ERROR: ' + msg];
  if (trace && trace.length) {
    msgStack.push( 'TRACE:' );
    trace.forEach( function(t) {
      msgStack.push( '->' + (t.file || t.sourceURL) + ': ' + t.line
    };
  console.error( msgStack.join('\n'));
  // exit with negative status code
  phantom.exit(1);
};
```