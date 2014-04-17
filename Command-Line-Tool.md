Examples:

    cat foo.csv | bokeh [hbar | scatter($1, $2,…) | line | etc.] file.html
  
    tail -f <something> | bokeh --host --port  scatter “docname”
  
    tail -f <something> | bokeh --username   # connects to bokehplots.com
