## Launch a form with data pre-populated
Forms can be launched and data can be pre-populated by formatting the URL as:

`<server>/ocms/activeform/<form-name>/new/0?populate=true&{question_label}={value}&{question_label}={value}`

For example:
`http://edge2.tsgrp.com/ocms/activeform/Simple CR/new/0?populate=true&Type of Change=Document&Priority of Change=High`