</a>OS Codenames</h3>
<p>GET URL - <code>/codenames/&lt;os_name&gt;</code><br>
Allowed values for &lt;os_name&gt; - <code>android</code>, <code>ubuntu</code>, <code>windows</code>, <code>macos</code><br>
RESPONSE<br>
Success (Status Code - <code>200</code>)</p>
<pre><code>{
    "codenames": [
        {
            "version": 9,
            "name": "Pie"
        },
        {
            "version": 8,
            "name": "Oreo"
        },
        {
            "version": 7,
            "name": "Nougat"
        }
    ],
    "os": "android"
}
</code></pre>