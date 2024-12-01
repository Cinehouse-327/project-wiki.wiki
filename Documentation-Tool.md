# JsDoc Documentation Tool

## Installation Process

Follow the steps shown in the YouTube Video below to install JsDoc:

[Installation Video](https://www.youtube.com/watch?v=Ai78LMH9kP4)

## Using JsDoc

Follow the steps shown in the YouTube Video below to learn how to generate documentation from JavaScript source codes using the JsDoc documentation tool:

[Using JsDoc Video](https://www.youtube.com/watch?v=FrUQnR4GTpQ)

## Source Code Documentation Example(implemented with Model, Controller and Routes):
### Source Code(review Model):

```import mongoose from 'mongoose';

/**
 * @typedef {Object} Review
 * @property {mongoose.Types.ObjectId} movie_id - The ID of the movie being reviewed.
 * @property {mongoose.Types.ObjectId} user_id - The ID of the user who wrote the review.
 * @property {string} title - The title of the review.
 * @property {number} rating - The rating given to the movie (usually between 1 and 5).
 * @property {string} review - The content of the review describing the user's thoughts about the movie.
 */

/**
 * Schema representing a review in the system.
 * @type {mongoose.Schema<Review>}
 */
const reviewSchema = new mongoose.Schema({
  /**
   * The ID of the movie being reviewed.
   * @type {mongoose.Schema.Types.ObjectId}
   * @required
   * @ref "Movie"
   */
  movie_id: {
    type: mongoose.Schema.Types.ObjectId,
    required: true,
    ref: 'Movie' // Reference to the Movie collection
  },

  /**
   * The ID of the user who wrote the review.
   * @type {mongoose.Schema.Types.ObjectId}
   * @required
   * @ref "User"
   */
  user_id: {
    type: mongoose.Schema.Types.ObjectId,
    required: true,
    ref: 'User' // Reference to the User collection
  },

  /**
   * The title of the review.
   * @type {string}
   * @required
   */
  title: {
    type: String,
    required: true
  },

  /**
   * The numerical rating given to the movie.
   * @type {number}
   * @required
   */
  rating: {
    type: Number,
    required: true
  },

  /**
   * The actual content of the review.
   * @type {string}
   * @required
   */
  review: {
    type: String,
    required: true
  }
});

/**
 * Review model for interacting with reviews in the database.
 * @type {mongoose.Model<Review>}
 */
const Review = mongoose.model('Review', reviewSchema);

export default Review;
 
```
### Source Code(review Routes):

```
import express from "express";
import { reviewController } from "../../controllers/aman/reviewController.js";

// Initialize the router for review-related routes
const router = express.Router();

/**
 * @route POST /add
 * @description Adds a new review.
 * @access Public
 * @param {Object} req - The request object, containing the review data in the body.
 * @param {Object} res - The response object to send the status or result.
 * @returns {Object} Response with status and message.
 */
router.post('/add', reviewController.addReview);

/**
 * @route GET /getreviews
 * @description Retrieves all reviews.
 * @access Public
 * @param {Object} req - The request object, no parameters required.
 * @param {Object} res - The response object containing the list of reviews.
 * @returns {Array} List of reviews in the response body.
 */
router.get('/getreviews', reviewController.getReviews);

// Export the router to be used in the main app
export default router;
```

### Source Code(review Controller):

```
import Review from '../../models/aman/reviewModel.js';

/**
 * Controller for handling review-related actions.
 * 
 * @module reviewController
 */
export const reviewController = {

  /**
   * Adds a new review for a movie.
   * 
   * @async
   * @function addReview
   * @param {Object} req - The request object containing review data.
   * @param {Object} req.body - The body of the request containing review details.
   * @param {string} req.body.movie_id - The ID of the movie being reviewed.
   * @param {string} req.body.user_id - The ID of the user submitting the review.
   * @param {string} req.body.title - The title of the review.
   * @param {number} req.body.rating - The rating given to the movie (e.g., 1 to 5).
   * @param {string} req.body.review - The content of the review.
   * @param {Object} res - The response object to send back the result.
   * @returns {Object} - A response object containing a success message and the newly created review.
   */
  addReview: async (req, res) => {
    const { movie_id, user_id, title, rating, review } = req.body;

    try {
      // Create a new review document using the provided data
      const newReview = new Review({
        movie_id,
        user_id,
        title,
        rating,
        review,
      });

      // Save the new review to the database
      const savedReview = await newReview.save();

      // Respond with a success message and the saved review
      res.status(201).json({
        success: true,
        message: 'Review added successfully.',
        review: savedReview,
      });
    } catch (error) {
      console.error('Error while adding review:', error);
      // Respond with an error message if an exception occurs
      res.status(500).json({
        success: false,
        message: 'Error adding review.',
        error: error.message,
      });
    }
  },

  /**
   * Retrieves all reviews for a specific movie.
   * 
   * @async
   * @function getReviews
   * @param {Object} req - The request object containing the query parameter.
   * @param {Object} req.query - The query parameters containing the movie ID.
   * @param {string} req.query.movieId - The ID of the movie for which reviews are being retrieved.
   * @param {Object} res - The response object to send back the result.
   * @returns {Object} - A response object containing the list of reviews.
   */
  getReviews: async (req, res) => {
    const { movieId } = req.query;

    try {
      // Fetch all reviews from the database matching the given movie ID
      const reviews = await Review.find({ movie_id: movieId });

      // Respond with the fetched reviews
      res.status(200).json({
        success: true,
        reviews,
      });
    } catch (error) {
      console.error('Error fetching reviews:', error);
      // Respond with an error message if an exception occurs
      res.status(500).json({
        success: false,
        message: 'Error fetching reviews.',
        error: error.message,
      });
    }
  },
};
```
# Documentation HTML File Snippet
![image](https://github.com/user-attachments/assets/7a6611ce-b4af-4e9e-a67f-c4238c73b9ca)
![image](https://github.com/user-attachments/assets/644b66cc-81db-4616-a307-dce59825486f)
![image](https://github.com/user-attachments/assets/41eb62fb-1ed4-45da-b691-157ecc72b0a9)
![image](https://github.com/user-attachments/assets/3fb9ca5f-548e-4cab-81aa-79f876ad56cf)
![image](https://github.com/user-attachments/assets/c78946f3-63cd-4f5c-bc05-4d642df9273f)
