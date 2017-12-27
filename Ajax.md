## Overview

The purpose of this assignment is to learn an alternative method of retrieving data from the server named _Ajax_.

## Instructions

Read up to and including step 3 of [Ajax - Getting Started](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).

Study and experiment with the following code.

~~~
// ajax.js
//
// The following ajax function assumes that all data sent and received is in
// the form of a json encoded object sent using an http POST message.

function ajax(url, reqObj, handler) {
    var req = new XMLHttpRequest();
    if (!req) {
        alert('Browser not supported.');
        return;
    }
    req.onreadystatechange = function() {
        var resp;
        if (this.readyState === XMLHttpRequest.DONE) {
            if (this.status === 200) {
                if (this.responseText.trim().length === 0) {
                    handler({});
                    return;
                }
                try {
                    resp = JSON.parse(this.responseText);
                } catch(e) {
                    handler({ 
                        result: 'error', 
                        msg: 'JSON.parse exception.\n' + this.responseText
                    });
                }
                handler(resp);
            } else {
                handler({ result: 'error', msg: 'Ajax error, status: ' + this.status});
            }
        }
    };
    req.open('POST', url);
    req.setRequestHeader("Content-type", "application/json");
    req.send(JSON.stringify(reqObj));
}
~~~
