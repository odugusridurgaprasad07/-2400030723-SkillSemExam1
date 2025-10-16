# -2400030723-SkillSemExam1
     import React, { useState } from 'react';
     import axios from 'axios';

     const AddPost = () => {
       const [title, setTitle] = useState('');
       const [body, setBody] = useState('');
       const [success, setSuccess] = useState(false);
       const [error, setError] = useState(null);
       const [isLoading, setIsLoading] = useState(false);

       const handleSubmit = async (e) => {
         e.preventDefault();
         setSuccess(false);
         setError(null);
         setIsLoading(true);

         try {
           const response = await axios.post('https://jsonplaceholder.typicode.com/posts', {
             title,
             body
           });

           console.log('Response:', response.data);
           setSuccess(true);
           setTitle('');
           setBody('');
         } catch (err) {
           console.error('Error submitting post:', err);
           setError('Failed to submit the post. Please try again.');
         } finally {
           setIsLoading(false);
         }
       };

       return (
         <div>
           <h2>Add New Post</h2>
           <form onSubmit={handleSubmit}>
             <div>
               <label htmlFor="title">Title:</label><br />
               <input
                 id="title"
                 type="text"
                 value={title}
                 onChange={(e) => setTitle(e.target.value)}
                 required
               />
             </div>

             <div>
               <label htmlFor="body">Body:</label><br />
               <textarea
                 id="body"
                 value={body}
                 onChange={(e) => setBody(e.target.value)}
                 required
               />
             </div>

             <button type="submit" disabled={isLoading}>
               {isLoading ? 'Submitting...' : 'Submit'}
             </button>
           </form>

           {success && <p style={{ color: 'green' }}>Post submitted successfully!</p>}
           {error && <p style={{ color: 'red' }}>{error}</p>}
         </div>
       );
     };

     export default AddPost;
     
