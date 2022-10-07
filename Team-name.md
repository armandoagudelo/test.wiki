Main Diagram:

```mermaid


flowchart TD;

    subgraph section [Diagram]

      A[[1. This is the text in the box]];
      B[[2. This is the text in the box]];
      C[[3. This is the text in the box]];
      D[[4. This is the text in the box]];
      E[[5. This is the text in the box]];
      click B "https://www.github.com" "Link for B" _self
      click C "https://www.github.com" "Link for B" _parent
      click D "https://www.github.com" "Link for B" _top
      A-->B;
      B-->C;
      C-->D;
      D-->E;
      E-->|Note|B;
    end
```


<details><summary>Detail</summary>

#### Another section
<p>
Integer iaculis cursus lacus, commodo cursus lorem imperdiet eu. Quisque a dolor vestibulum, dapibus erat vitae, lacinia elit. Nam aliquam ipsum nec lacus condimentum porta. Maecenas scelerisque suscipit libero, eget sollicitudin dui eleifend sed. Suspendisse sagittis ipsum vel risus ullamcorper, non pharetra nisl fermentum. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Nulla vehicula augue vel eros malesuada, eu accumsan erat imperdiet. 
</p>
</details>
