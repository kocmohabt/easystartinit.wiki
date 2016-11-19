# Start project with Gulp

Before you start configuring Gulp project, make sure that you have node.js installed on your computer. Check [How to install Node.js](https://github.com/kocmohabt/easystartinit/wiki/How-to-install-Node.js)

If already have node.js we can start configuring our project.

1. Create project folder (for example `/gulp-project`)
2. Open the `/gulp-project` folder and [run cmd from this folder](/). 
3. Type `npm init` and run this command. Answer on the questions in cmd right as this command will finish, in you folder you'll see the `package.json` file. This config file will hold all our project dependencies.
4. Now we have install Gulp plugin globally (if we didn't do it earlier).

    Run next command.
    ```
    npm install gulp -g
    ```
5. After that we have to install gulp locally for out specific project
    
    Run next command.
    ```
    npm install gulp --save-dev
    ```
6. Install other packages that we will use in our project.

    Run next commands
    
    to install [SASS](http://sass-lang.com/)
    ```
    npm install gulp-sass --save-dev
    ```

    to install [PostCSS](http://postcss.org/)
    ```
    npm install gulp-postcss --save-dev
    ```

    to install [Autoprefixer](https://autoprefixer.github.io/)
    ```
    npm install autoprefixer --save-dev
    ```

    to install [Browsersync](https://www.browsersync.io/)
    ```
    npm install browser-sync --save-dev
    ```

    to install [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
    ```
    npm install gulp-sourcemaps --save-dev
    ```

    or you can install all these packages by one command
    ```
    npm install gulp gulp-sass gulp-postcss autoprefixer browser-sync gulp-sourcemaps --save-dev
    ```
7. Once you'll finish installation you have to create `gulpfile.js` file in the root of your project folder and putt code bellow there.

   ```javascript
   var gulp         = require('gulp'),
        postcss      = require('gulp-postcss'),
        sass         = require('gulp-sass'),
        autoprefixer = require('autoprefixer'),
        browser      = require('browser-sync'),
        sourcemaps   = require('gulp-sourcemaps');
    	
    gulp.task('build:sass', function () {
      return gulp.src('scss/**/*.scss')
            .pipe(sourcemaps.init())
            .pipe(sass().on('error', sass.logError))
            .pipe(postcss([ autoprefixer({ browsers: ['last 2 versions'] }) ]))
            .pipe(sourcemaps.write('.'))
            .pipe(gulp.dest('./css'))
            .pipe(browser.stream({match: '**/*.css'}));
    });

    // Starts a BrowerSync instance
    gulp.task('serve', ['build:sass'], function(){
        browser.init({
            server: {
                baseDir: "./"
            }
        });
    });

    // Runs all of the above tasks and then waits for files to change
    gulp.task('default', ['serve'], function() {
        gulp.watch(['scss/**/*.scss'], ['build:sass']);  
        gulp.watch('./**/*.html').on('change', browser.reload);
    });
   ```

8. Run gulp task for our project.

   Type in cmd (from root folder our project) `gulp`.


# Reference

- [NPM Documentation](https://docs.npmjs.com/)