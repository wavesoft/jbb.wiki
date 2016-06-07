## Requirements

You need the following `npm` modules installed:

```
npm install gulp gulp-jbb 
```

In addition you need the profiles you are using:

```
npm install jbb-profile-three
```

## Example gulpfile.js

```javascript
var gulp  = require('gulp');
var jbb   = require('gulp-jbb');

gulp.task('bundles', function() {
    return gulp
        .src([
            'mybundle.jbbsrc'
        ])
        .pipe(jbb({
            'profile': 'three'
        }))
        .pipe(gulp.dest('build'));
});
```
