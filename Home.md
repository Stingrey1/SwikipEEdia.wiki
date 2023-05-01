# Welcome to the SwikipEEdia wiki!

```html
<script>
    var sites = [
        'http://www.google.com',
        'http://www.stackoverflow.com',
        'http://www.ucla.edu',
        'http://www.youtube.com'
    ];

    function randomSite() {
        var i = parseInt(Math.random() * sites.length);
        location.href = sites[i];
    }
</script>
<a href="#" onclick="randomSite();">Random</a>
```

