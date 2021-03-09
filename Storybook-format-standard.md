## 1. Stories, sub-stories, & knobs

Components are building blocks of a page. Regardless of the degree of complexity, they should be demoed as stories at root level.

Components always have a default variant. Other variations of a component maybe arise based on differences in the following properties. Variants are shown as second level stories nested inside a component. 

- size 
- height
- image or no image
- child component

Both components and variants names should be in **sentence case**.

**Example**

> Feature card block   
>> Medium   
>> Large   

Never expose unnecessary props as knobs unless proposed in design spec. Examples of acceptable props for demoing as knobs are: 
- In Card group, `Number of cards`
- In CTA, `CTA type (cta-type)`
- In Lightbox Media Viewer, `Open (open)`

Examples of unacceptable props for demoing, but should be kept in documentation:
- In Lightbox Media Viewer, `Disable user-initiated close action (Call event.preventDefault() in dds-expressive-modal-beingclosed event)
`
- In Carousel, `Number of cards per page (--dds--carousel-page-size CSS custom property)`

## 2. Sequence 

Components (root level stories) should be in **alphabetical order** based on component names.

Variants (sub stories) should be **ordered by complexity**, with the simplest story first, and more complex story later. 

**Example**

> CTA
>> Text   
>> Button   
>> Card   
>> Feature   

## 3. Rendering in viewport

UI components should be rendered **16px from top and 16px from left of viewport top left** corner. 

![viewport-ui-component.png](https://images.zenhubusercontent.com/5be09c3a6102900c6d16d991/1f8b0245-c923-4d51-82ed-39864a05849b)

Layout components should be rendered **on the IBM 2x grid**, correctly to design intent. 

![viewport-layout-component.png](https://images.zenhubusercontent.com/5be09c3a6102900c6d16d991/b57d9020-c8dc-4f08-bebc-5b3cf56a0d79)

## 4. Realistic content

- Always use realistic content in the stories demoing the component. Avoid "lorem ipusm" or "link text" that should never appear on IBM.com production website.  
- When repeated components are demoed, eg. in Card group, content in each component should not repeat.
- Use good, polished placeholder images that aligns to [IBM Design Language photography](https://www.ibm.com/design/language/photography/overview) or [illustration](https://www.ibm.com/design/language/illustration/overview/) standard.


## 0. The End 

                     `. ___
                    __,' __`.                _..----....____
        __...--.'``;.   ,.   ;``--..__     .'    ,-._    _.-'
  _..-''-------'   `'   `'   `'     O ``-''._   (,;') _,'
,'________________                          \`-._`-','
 `._              ```````````------...___   '-.._'-:
    ```--.._      ,.                     ````--...__\-.
            `.--. `-`                       ____    |  |`
              `. `.                       ,'`````.  ;  ;`
                `._`.        __________   `.      \'__/`
                   `-:._____/______/___/____`.     \  `
                               |       `._    `.    \
                               `._________`-.   `.   `.___
                                             SSt  `------'`
