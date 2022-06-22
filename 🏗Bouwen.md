## Ik heb van basis begonnen met bouwen :
Eerste  heb ik  de MoScoW  must have om te implementeren 
 
* functionaliteiten die absoluut essentieel zijn
  *   - UI-Stack
   *  - articles
   *  - ui events
    * - progressive enhancement
    * - Icon
   *  - Prevent empty messages
    * - Styling
   *  - Wiki
   *  - Readme
Waarop heb ik de huisstijl van FDND toepassen , met kleuren ,  layout ,contrast  ,typografie en formulieren.
Ik heb html bestand gezeten en css ook 
Na maak ik html en css , heb ik direct  met styling en graphic design oplossen. Daarna start ik met functionaliteit maken .
## home en article pages:
Ik heb site met  drie parte pages  eerste page: home page bestaat uit  header  waar de logo en  knop die leidt naar writing page daar kan je  nieuwe artikel schrijven en  publiceren. Ook staat in home page alle artikelen die al de authors gepubliceerd: hier gebruik ik ID om specific  artikel te kiezen hieronder code voorbeeld 
* 
`


<% s.forEach(smartzone) => {%>

                    <a href="/article/<%- smartzone.smartzoneId %>">
                        <article class="aside-content" >
                                    <h6 ><%- smartzone.name %></h6>
                                    <img class="aside-imge" src="<%- smartzone.image %>" alt="ocean">
                                    <p class="aside-parph">
                                    <%- smartzone.description %>  
                                    </p>
                        </article>
                    </a>
                <% }) %>

`
 

Dit in home page . En ook heb ik in routes individueel router voor  specific artikelen weergeven zoals je zien in de  code hieronder :
* `router.get('/article/:postId', (request, response) => {
    fetchJson(`${BasUrl}/${request.params.postId}`).then((jsonData) => {
      // console.log(jsonData)
      response.render('pages/article', {
        title: 'Voorbeeld titel',
        data: jsonData.data[0],
      })
    })
  })
 
 
async function fetchJson(url, postData = {}) {
   return await fetch(url, postData)
   .then((response) => response.json())
   .catch((error) => error)
}
 
module.exports = router

`
  
