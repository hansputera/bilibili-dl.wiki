## Endpoints
1. `/api/search`  You can search anime OR video title here, you can use `?url` in the query OR `url` in the body request with POST method.
2. `/api/meta`  Get video OR anime information, like title, description or synopsis, thumbnail, limited areas, genre, original title (if it's an anime, it would be in Japanese), and published date. The usage is same like no.1
3. `/api/playurl`  You are able to download the free contents of video (360-720P resolutions), the response of this endpoint contains audios, and videos (separated), you need to merge them (you could use FFMPeg). The API Usage is same like no.1
4. `/api/subtitle` Setting up the video subtitle from this endpoint, the response is in [_SRT_](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjvwZeZg9H7AhXTErcAHUfACqgQFnoECBAQAw&url=https%3A%2F%2Fmailchimp.com%2Fresources%2Fwhat-is-an-srt-file%2F&usg=AOvVaw1Zy0udCRpIAiqkw8PioQvW) format. The API usage, you need to fill the `?id` (query) OR `id` (body request) with episode id (only available for anime), and `?locale` (query) OR `locale` (body request) with available locales.

## Examples
```ts
import got from 'got';

(async() => {
 const response = await got.get('https://bilibili-dl.vercel.app/api/search', {
  searchParams: {
    query: 'AMV Boruto',
  }
 }).json<{
   title: string;
   id: number;
   url: string;
   description: string;
   views: string;
   genre: string;
   rating: number;
   duration: string;
   type: 'video' | 'anime';
 }[]>();

 console.log(response); // [ {title: '....', id: 000..., url: 'https://....', description: '....', genre: '....', duration: '00:00:..', rating: 2.1, type: 'video', views: '1.3K' }, { ... } ]
})();
```