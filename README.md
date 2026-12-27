# pagez

**For avid readers and storytellers.** A mobile app to read books, talk about them, and follow the people who write them.

<p align="center">
  <a href="docs/demo.mp4"><img src="docs/demo.webp" alt="pagez demo: a bookshelf, a reader, a book community and an author dashboard" width="100%"></a>
  <br><sub><a href="docs/demo.mp4">Watch with sound</a></sub>
</p>

<sub>The books and posts in the video are made up.</sub>

## For readers

- **Home:** pick up where you left off, see what's trending
- **Reader:** page through a book with your place in the chapter always visible
- **Library and reading lists:** keep your books organized
- **Communities:** posts and discussion for each book
- **Search:** find books and filter the results

## For authors

- **Dashboard:** an engagement score, readers, likes and comments
- **Books and notes:** manage your work and share notes with readers
- **Community:** talk to the people reading you

> [!NOTE]
> This is the app's front end. The screens and navigation work, and the content is sample data. There's no backend yet.

## Run it

```bash
git clone https://github.com/Dhivyeshp/Pagez.git
cd Pagez
npm install
npm start
```

Scan the QR code with Expo Go, or press `i`, `a` or `w` for iOS, Android or the browser.

## Where things live

```
app/(auth)/        sign-up, login and phone verification
app/author/        everything on the author side
app/profile/       your profile, and becoming an author
app/search/        search and filters
app/reader.tsx     the reader
src/components/    shared pieces
src/constants/     colors, fonts and sizes
```

Built with React Native, Expo Router and TypeScript.
