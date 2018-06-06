It may happen that you have used a previous version of urplus and you want to download your remarks and load it locally to avoid starting from zero.

If you have already **downloaded your remarks from the previous version** and would like to load these locally, there is a helper [`load_remarks` function](https://github.com/michaelhays/urplus/blob/master/backend/remarks/utils.py#L4) that you can use like so:

``` bash
# run Python shell
pipenv run python manage.py shell

# from inside Python shell
from remarks.utils import load_remarks
remarks = { ... }  # Paste the entire remark dictionary here
load_remarks(remarks)
```