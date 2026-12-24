---
title: About
params:
  pageHeader:
    enabled: true
    condensed: true
    heading: About

  components:
    - type: content
      content: |-
        ## Heading 2
        
        This is the about page.

        {{< alert variant="success" >}}
        This alert is a **Hugo shortcode** inside a rich-text field.
        {{< /alert >}}

        {{< button text="Contact us" url="/contact/" variant="primary" >}}
---
