For working with ApiClient toy should import ApiClient to your component. 
Like this: 
import ApiClient from '...';

Then, create instance of ApiClient to work with it (ApiClient class use SingleTon pattern, if you want to change api_key, you can do this in index.js core file, where initial instance is). Like this: 
const api = new ApiClient();

Then, you can use any methods from class. Like this:
api.filterBy(...).then(response => ...);

Methods: 
```dif
 filterBy(filterObj)
 * return response of filtered films
 * in filterObj you should create fields with filter. 
 * Object should be like this: 
 {
    query: 'Some title', // required
    page: 5, // optional
 }
```

```dif
 detailsFromFilm(id)
 * return response of current film
 * id - ID of selected film
```

```dif
 filterWithGenres(genreObj)
 * return response of filtered films
 * in genreObj you should create fields with filter. 
 * Object should be like this: 
 {
    with_genres: '1, 3', // required
 }
```

```dif
 getAllGenres()
 * return response of all genres
```