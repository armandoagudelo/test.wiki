Here is a simple flow chart:

```mermaid
flowchart TD;
A[[1. This is the text in the box]];
B[[2. This is the text in the box]];
C[[3. This is the text in the box]];
D[[4. This is the text in the box]];
E[[5. This is the text in the box]];
subgraph Subgraph title
    graph definition
    A-->B;
    B-->C;
    C-->D;
    D-->E;
    E-->|Note|B;
end
```


<details><summary>Detail</summary>
<p>

#### We can hide anything, even code!

```ruby
   puts "Hello World"
```

</p>
</details>
