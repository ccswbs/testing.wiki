** This information is outdated and incomplete, do not reference this page. Update pending. **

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

## Event

|      Field      |  Type  | Required |    Default    | Notes |
| --------------- | ------ | -------- | ------------- | ----- |
| type            | string | true     |               |       |
| title           | string | true     |               |       |
| tid             | int    | false    | _none         |       |
| all_day         | bool   | false    | false         |       |
| show_todate     | bool   | false    | true          |       |
| start_date      | object | false    | {}            |       |
| start_date.date | string | false    | Date()        | String with the format: "MMM DD YYYY", use Util.FormatDate with "M j Y". |
| start_date.time | string | false    | 12:00pm       | String with the format: "#:#am|pm". |
| end_date.date   | string | false    | Date()        | Same format as start_date.date. |
| end_date.time   | string | false    | Date()        | Same format as start_date.time. |
| location        | object | false    | {}            |       |
| location.value  | string | false    | " "            |       |
| location.format | string | false    | filtered_html |       |
| body            | object | false    | {}            |       |
| body.value      | string | false    | " "            |       |
| body.summary    | string | false    | body.value    |       |
| body.format     | string | false    | filtered_html |       |
| link            | object | false    | {}            |       |
| link.title      | string | false    | " "            |       |
| link.url        | string | false    | " "            |       |
| tags            | string | false    | " "            | Comma-separated list of tags. |

**Minimal Example:**
```javascript
{
    type:"event",
    title:"Event Title"
}
```

**Full Example:**
```javascript
{
	type:"event",
	title:"Event Title",
	tid:"21", // Make sure this exists or you will get an error!
	all_day:[true|false],
	show_todate:[true|false],
	start_date:{
		date:"Apr 26, 2017",
		time:"10:45am"
	},
	end_date:{
		date:"Apr 27, 2017",
		time:"10:45am"
	},
	location:{
		value:"Test location",
		format:"full_html|filtered_html|plain_text"
	}
	body:{
		value:"News article text.",
		summary:"News article summary.",
   		format:"full_html|filtered_html|plain_text",
	}
	link:{
		title:"Link Title",
		url:"http://www.example.com"
	}
	tags:"test, tags, here"
}
```