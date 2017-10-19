use [compression-webpack-plugin](https://github.com/webpack-contrib/compression-webpack-plugin)
```
        new CompressionPlugin({
          asset: "[path].gz[query]",
          algorithm: "gzip",
          test: /\.js$|\.css$|\.html$/,
          threshold: 10240, //Only assets bigger than this size are processed. In bytes.
          minRatio: 0.8 //Only assets that compress better that this ratio are processed
        })

```
the browser tells the server if it supports GZip, if it does, it sends the .gz version of the file, else it sends the text version. The browser decodes the file, and loads it into the html. All you see is the decoded version.    

If the Server is sends the .gz version, but it is broken at the browser then the .gz file is not correctly made.
