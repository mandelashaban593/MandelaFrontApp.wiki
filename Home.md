# ## **Welcome to the MandelaFrontApp wiki!**
## The MandelaFrontApp  has only one page   which displays all records from an api.

The main file is called App.js file which has the following functions and variables explained.

export default class App extends Component {
  constructor(props) {
    super(props)
    this.state = {
      posts: [],
      currentPage: 1,
      postsPerPage: 5,
    }
  }

The above function declares variables posts, currentPage and postsPerPage that is meant to be used in the entire project .


componentDidMount = async () => {
    const allPosts = await axios.get('https://jsonplaceholder.typicode.com/posts').then((res) => res.data) //receive response then convert it to json.
    if (allPosts.length !== 0) {
      this.setState({ posts: allPosts })
    }
  }

The above function is used for fetching data from the api and stores the data in variable posts.


paginate = (pageNumber) => {
    this.setState({ currentPage: pageNumber })
  }


The above statement is used for storing the number of the current page 

render() { // Handles pagination 
    const { posts, currentPage, postsPerPage } = this.state
    var currentPosts = []
    if (posts.length !== 0) {
      const indexOfLastPost = currentPage * postsPerPage;
      const indexOfFirstPost = indexOfLastPost - postsPerPage;
      currentPosts = posts.slice(indexOfFirstPost, indexOfLastPost);
    }

The above function is used for calculating and storing the number of records for the current page to be displayed


 return (
      <div className='container mt-3' style={{flex:1, backgroundColor:'#90EE90'}}>
        <h4 style={{textAlign: "center",color:"blue"}}>Mandela Front App</h4>
        <table style={{width: "900px", padding: "30px",backgroundcolor:'#223336',color:'white'}} className="app-container table table-striped rounded-lg border-none shadow-xl">
<tbody>
<tr>
  <th style={{padding: "20px"}}>Id</th>
  <th style={{padding: "20px"}}>Title</th>
  <th style={{padding: "20px"}}>Body</th>
</tr>
          {
            currentPosts.length !== 0 ? currentPosts.map((post, index) => (
               <tr key={post.id} style={{color:'#F0FFF0'}}>
    <td style={{padding: "20px"}}>{post.id}</td>
    <td style={{padding: "20px"}}>{post.title}</td>
    <td style={{padding: "20px"}}>{post.body.substring(0, 100) }</td>
   
  </tr>
            )) : <div>Loading...</div>
          }          
       
</tbody>
</table>



<div className="mt-4 mr-3 d-flex justify-content-end" >
  <Pagination
postsPerPage={postsPerPage}
 totalPosts={posts.length}
 currentPage={currentPage}
 paginate={this.paginate}
            />
         </div>
      </div>
    )


The above function is used for displaying the records and the pagination details


The project folder contains ### ScreenRecord folder that shows that the project is working well.

The project folder also contains the ### Use Case folder that shows what the user is accessing the application for.

The project folder also contains###  wireframe folder that shows the design of the system 

