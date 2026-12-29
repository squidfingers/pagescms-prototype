---
title: About
params:
  pageHeader:
    enabled: true
    condensed: true
    heading: About
  components:
    - content: |-
        ## Heading 2

        This is the about page.

        | Col 1 | Col 2 | Col 3 |
        | ------- | ------- | ------- |
        | Cell 1a | Cell 2a | Cell 3a |
        | Cell 1b | Cell 2b | Cell 3b |

        {{< alert variant="success" >}}
        This alert is a **Hugo shortcode** inside a rich-text field.
        {{< /alert >}}

        {{< button text="Contact us" url="/contact/" variant="primary" >}}
      type: content
---
