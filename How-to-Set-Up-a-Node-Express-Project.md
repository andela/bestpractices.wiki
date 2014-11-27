*This guide is a work in progress.*

## Install Node (on OSX via Homebrew)

```
brew update
brew install node
```

## Set up Express

Make a directory for your project and change to it:

```
mkdir myproject
cd myproject
```

The first step is to install Yeoman and the [Express generator for Yeoman](https://github.com/petecoop/generator-express).

```
$ npm install -g yo generator-express gulp
```

Once you've installed the Express generator, run it.
```
$ yo express
```

Choose the following options when prompted:

- Version: Basic
- View engine: Jade
- CSS preprocessor: Sass
- Build tool: Gulp

## Review the output of the generator and the generated app

* Especially this: "Running bower install & npm install for you to install the required dependencies. If this fails, try running the command yourself"
* Note that `bower` and `npm` are used for dependency management.
* Here's a good summary of the various Node package managers and their pros/cons: [Bower vs Browserify](http://ilikekillnerds.com/2014/11/bower-vs-browserify/)

## Verify that your Express app works

Run the `gulp` task, then visit `http://localhost:3000` to verify that you see an actual valid web page and not an error. You should see a page that says "Welcome to Express".
```
$ gulp
```

## Set up your first test

Let's create a file called `spec/test.js` (you'll have to create the `spec` directory) with the following content:

```javascript
// spec/test.js

var Browser =  require('zombie');

describe('Home page content', function() {
  it('contains "coming soon"', function(done) {
    var browser = new Browser();
    browser.visit('http://localhost:3000', function() {
      expect(browser.html('p')).toContain("Coming Soon");
      done();
    });
  });
});
```

Now we'll need to get the test to actually run. We'll do this with the help of the `gulp-jasmine` and `zombie` modules. Install both of these.
```
$ npm install --save-dev gulp-jasmine zombie
```

Next we'll add a `test` task to your `gulpfile.js`. Here's a complete example of a valid `gulpfile` although all you need is the `test` task and the `require` statements to make `jasmine`, `app` and `server` available.

```javascript
// gulpfile.js

'use strict';

var gulp = require('gulp'),
  nodemon = require('gulp-nodemon'),
  livereload = require('gulp-livereload'),
  sass = require('gulp-ruby-sass'),
  jasmine = require('gulp-jasmine'),
  app = require('./app'),
  server = require('http').createServer(app);

gulp.task('sass', function () {
  return gulp.src('./public/css/*.scss')
    .pipe(sass())
    .pipe(gulp.dest('./public/css'))
    .pipe(livereload());
});

gulp.task('watch', function() {
  gulp.watch('./public/css/*.scss', ['sass']);
});

gulp.task('develop', function () {
  livereload.listen();
  nodemon({
    script: 'bin/www',
    ext: 'js jade',
  }).on('restart', function () {
    setTimeout(function () {
      livereload.changed();
    }, 500);
  });
});

gulp.task('test', function() {
  server.listen(3000);
  return gulp.src('spec/test.js')
    .pipe(jasmine())
    .on('end', function () {
      server.close();
    });
});

gulp.task('default', [
  'sass',
  'develop',
  'watch'
]);
```

Now if you run `gulp test` on the command line it should run your test. (It should fail.)

```
$ gulp test
```

Change the content of the home page to make the test pass.

TODO: Show how to use a non-hard-coded port number that's something other than 3000, which would conflict with the dev server.