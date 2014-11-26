
```
$ npm install -g yo generator-express
$ yo express
```

Version: Basic
View engine: Jade
CSS preprocessor: Sass
Build tool: Gulp

```
$ gulp
```

See "Welcome to Express"

add spec/test.js

```
$ npm install --save-dev gulp-jasmine zombie
```

gulpfile:
```javascript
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