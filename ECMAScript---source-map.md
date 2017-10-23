A source map is a file that maps from the transformed source to the original source, enabling the browser to reconstruct the original source and present the reconstructed original in the debugger.   
Basically it's a way to map a combined/minified file back to an unbuilt state.

To enable the debugger to work with a source map, you must:
* generate the source map
* include a comment in the transformed file, that points to the source map. The comment's syntax is like this:
```
//# sourceMappingURL=http://example.com/path/to/your/sourcemap.map
```

以下 Development 模式下 source map不单独生成文件

### Development
* eval - Each module is executed with `eval()` and `//@ sourceURL`. This is pretty fast. The main disadvantage is that it doesn't display line numbers correctly since it gets mapped to transpiled code instead of the original code (No Source Maps from Loaders).  
* eval-source-map - Each module is executed with `eval()` and a SourceMap is added as a DataUrl to the `eval()`. Initially it is slow, but it provides fast rebuild speed and yields real files. Line numbers are correctly mapped since it gets mapped to the original code. It yields the best quality SourceMaps for development.  
* cheap-eval-source-map - Similar to eval-source-map, each module is executed with `eval()`. It is "cheap" because it doesn't have column mappings, it only maps line numbers. It ignores SourceMaps from Loaders and only display transpiled code similar to the eval devtool.  
* cheap-module-eval-source-map - Similar to cheap-eval-source-map, however, in this case Source Maps from Loaders are processed for better results. However Loader Source Maps are simplified to a single mapping per line.
### Production
* source-map - A full SourceMap is emitted as a separate file. It adds a reference comment to the bundle so development tools know where to find it.  
* hidden-source-map - Same as source-map, but doesn't add a reference comment to the bundle. Useful if you only want SourceMaps to map error stack traces from error reports, but don't want to expose your SourceMap for the browser development tools.
* nosources-source-map - A SourceMap is created without the sourcesContent in it. It can be used to map stack traces on the client without exposing all of the source code. You can deploy the Source Map file to the webserver.
