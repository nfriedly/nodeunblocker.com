# nodeunblocker.com

Evade internet censorship!

The original nodeunblocker.com is gone, but it's now easier than ever to deploy your own copy.

[![Deploy to AWS](https://oneclick.amplifyapp.com/button.svg)](https://console.aws.amazon.com/amplify/home#/deploy?repo=https://github.com/nfriedly/nodeunblocker.com)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fnfriedly%2Fnodeunblocker.com)

### Sponsors

[![Byteful](.github/sponsors/byteful/node-unblocker_Byteful_Wide.png)](https://byteful.com/?utm_source=github&utm_medium=github-sponsor&utm_campaign=node_unblocker_github_sponsorship)

[Byteful](https://byteful.com/?utm_source=github&utm_medium=github-sponsor&utm_campaign=node_unblocker_github_sponsorship) supplies ethical residential, mobile, ISP, and datacenter proxies, plus scraping and AI automation tools. Use code `NODEUNBLOCKER10`: 10% off residential proxies.

## Now with YouTube support (sort of)

I went ahead and activated the [youtube example](https://github.com/nfriedly/node-unblocker/blob/master/examples/youtube/youtube.js), it replaces youtube.com video pages with a custom page that just streams the video (but actually works). 

To disable it just add `//` to the beginning of [this line of code in app.js](https://github.com/nfriedly/nodeunblocker.com/blob/29342cd97fc687f115c65e3e17c9be755b5beaf9/app.js#L59) like so:

```js
//        youtube.processRequest
```

## Running the website on your computer

1. Install [node.js](http://nodejs.org/)
2. [Download the code](https://github.com/nfriedly/nodeunblocker.com/archive/master.zip)
3. Unzip it
4. Open up a terminal/command line
5. `cd` into the directory
6. Run `npm install` to grab the dependencies.
7. Run `npm start` to start the server. It should spawn a new instance for each CPU core you have.

(Note: running `node app.js` will start up a single worker, whereas `npm start` will start up multiple workers and a watchdog process via the [Gatling](https://npmjs.org/package/gatling)
package.)

After that, it will be live on your computer and accessible from your computer at http://localhost:8080/ - accessing it from another computer is beyond the scope of this guide, but it is possible.

## Running the website on Vercel/AWS/etc

This project should be runnable without modification on many cloud providers. Clone/download the code and deploy it, or just click one of the buttons above.

### Youtube support

The [custom youtube page example](https://github.com/nfriedly/node-unblocker/blob/master/examples/youtube/youtube.js), but Google may detect and block it. 

To disable it just add `//` to the beginning of [this line of code in app.js](https://github.com/nfriedly/nodeunblocker.com/blob/29342cd97fc687f115c65e3e17c9be755b5beaf9/app.js#L59) like so:

```js
//        youtube.processRequest
```


# About the project

The the core of the nodeunblocker.com has been extracted into a [standalone library](https://github.com/nfriedly/node-unblocker) to make it more flexible, but everything you need to run the website is right here.

This project is released under the terms of the [GNU Affero General Public License version 3](https://www.gnu.org/licenses/agpl-3.0.html).

All source code is copyright [Nathan Friedly](http://nfriedly.com/).
