**Notes:**
- For any 'tid' field, if providing a term ID, make sure the term exists or you will get an error

## Page
```javascript
var node_data = {
    type:"page",
    title:"Page Title",
    tid:"21|_none",
    body:{
        value:"Main text for the body of the page."
        summary:this.value,
        format:"full_html|filtered_html|plain_text"
    },
    tags:"some, tags, with, commas"
};
```