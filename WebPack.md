> WebPack 2.0 不支持IE8
# Modules
The **import** and **export** statements have been standardized in [ES2015](https://babeljs.io/learn-es2015/). Although they are not supported in most browsers yet, webpack does support them out of the box.

Behind the scenes, webpack actually "transpiles" the code so that older browsers can also run it. If you inspect `dist/bundle.js`, you might be able to see how webpack does this, it's quite ingenious! Besides *import* and *export*, webpack supports various other module syntaxes as well, see Module API for more information.

Note that webpack will not alter any code other than import and export statements. If you are using other [ES2015 features](http://es6-features.org/), make sure to [use a transpiler](https://webpack.js.org/loaders/#transpiling) such as [Babel](https://babeljs.io/) or [Bublé](https://buble.surge.sh/guide/) via webpack's [loader system](https://webpack.js.org/concepts/loaders/).

Version 2 of webpack supports ES6 module syntax natively, meaning you can use import and export without a tool like babel to handle this for you. **Keep in mind that you will still probably need babel for other ES6+ features.** 

# postcss
PostCSS is a tool for transforming styles with JS plugins. These plugins can lint your CSS, support variables and mixins, transpile future CSS syntax, inline images, and more.  
* `cssnano`  is a modular CSS minifier.  
  currently, `cssnano` is bundled with `css-loader`, so you don't need to load it yourself. However, you can also use `cssnano` explicitly with `postcss-loader`.
* `autoprefixer`  adds vendor prefixes, using data from Can I Use.
* `postcss-cssnext`  allows you to use future CSS features today (includes  `autoprefixer ).
# Css Loader 
The  `css-loader` interprets  `@import`  and  `url()`  like  import/require()  and will resolve them.
# Style Loader
Adds CSS to the DOM by injecting a  `<style>`  tag