# Analysis of the CORD19 dataset

## NLP

### Embeddings
1. [TF-Hub CORD-19 Swivel Embeddings](https://www.tensorflow.org/hub/tutorials/cord_19_embeddings_keras)  
2. "Mechanistic" embeddings, in the sense of _biological mechanism_:
   1. How was the Swivel embedding created?  
      From the dataset description:  
      > **Model**  
      >   
      > The embeddings were trained with [Swivel co-occurrence matrix factorization](https://arxiv.org/abs/1602.02215) for 40 epochs using the [Google Cloud AI Hub text2hub pipeline](https://aihub.cloud.google.com/u/0/p/products%2F4a91d2d0-1fb8-4e79-adf7-a35707071195). The model maps from text to 128-dimensional vectors and has a vocabulary size of 135168 tokens as well as an OOV bucket.  
      > 
      > The model was trained on the titles, authors, abstracts, body texts, and reference titles of articles in the CORD-19 dataset. Text from the commercial use, non-commercial use, custom license, and bioRxiv/medRxiv subsets was included in the training corpus. The co-occurrences are calculated using a sliding window of 10 tokens over text in the training corpus. Tokens are determined by splitting on space and stripping tokens in `string.punctuation`. Tokens are included in the vocabulary of the model if they occur at least 50 times in the corpus.  
   2. How differently can the embedding be created?  

