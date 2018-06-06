It may happen that you have used a previous version of urplus and you want to download your remarks and load it locally to avoid starting from zero.

If you would like to download all of your remarks for a project, navigate to the [Mentor Dashboard](https://mentor-dashboard.udacity.com/reviews/overview), open the dedicated Console by pressing `Ctrl+Shift+J` (`Cmd+Opt+J` on Mac), and paste the following JavaScript code to the Console:

var projectName = 'Online Resume';

```javascript
/* Do not modify the code below. */
/*********************************/
var jwt =  document.cookie.substring(
  document.cookie.indexOf('; _jwt=') + 7,
  document.cookie.indexOf(';', document.cookie.indexOf('; _jwt=') + 7),
);
var copy = copy;
fetch(`//urplus.herokuapp.com/api/v1/remarks/all/?project_name=${projectName}`, {
  headers: new Headers({ Authorization: jwt })
})
  .then(response => response.json())
  .then((json) => {
    copy(json);
    if (json.comments.length == 0 &&
        json.critiques.length == 0 &&
        json.generalComments.length == 0) {
      console.log('Didn\\'t find any remarks, try checking projectName for typos.')
    } else {
      console.log('Copied remarks to clipboard!');
    }
  });
```

> Be sure to replace `Online Resume` with whatever project you would like to download. This will copy all of your remarks of the specified project to your clipboard, in JSON format. You will probably want to paste this to a `.json` file and save it locally.