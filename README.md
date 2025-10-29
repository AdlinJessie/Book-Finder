# Book-Find
import React, { useState, useEffect, useRef } from "react";

// BookFinder component (default export)
// - Uses OpenLibrary's search.json endpoint: https://openlibrary.org/search.json?title={bookTitle}
// - OliveGreen background (inline style) as requested
// - Tailwind utility classes are used for layout and spacing

export default function BookFinder() {
  const [query, setQuery] = useState("");
  const [books, setBooks] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const debounceRef = useRef(null);

  useEffect(() => {
    if (!query) {
      setBooks([]);
      setError(null);
      return;
    }

    // Debounce the search so we don't spam the API on every keystroke
    setLoading(true);
    setError(null);
    if (debounceRef.current) clearTimeout(debounceRef.current);

    debounceRef.current = setTimeout(() => {
      fetchBooks(query);
    }, 450);

    return () => {
      if (debounceRef.current) clearTimeout(debounceRef.current);
    };
  }, [query]);

  async function fetchBooks(title) {
    try {
      const url = `https://openlibrary.org/search.json?title=${encodeURIComponent(
        title
      )}`;
      const res = await fetch(url);
      if (!res.ok) throw new Error(`API error: ${res.status}`);
      const data = await res.json();
      // Keep the most useful fields
      const docs = (data.docs || []).slice(0, 30).map((d) => ({
        key: d.key,
        title: d.title,
        author_name: d.author_name || [],
        first_publish_year: d.first_publish_year,
        cover_i: d.cover_i,
        edition_count: d.edition_count,
        subject: d.subject ? d.subject.slice(0, 6) : [],
      }));

      setBooks(docs);
      setLoading(false);
    } catch (err) {
      setError(err.message || "Failed to fetch");
      setLoading(false);
    }
  }

  return (
    <div
      className="min-h-screen p-6 flex items-start justify-center"
      style={{ backgroundColor: "violet" }}
    >
      <div className="w-full max-w-4xl">
        <center>
          <header className="mb-6">
            <h1 className="text-3xl font-bold text-white">Book Finder</h1>
            <p className="text-sm text-gray-100/80 mt-1"></p>
          </header>
        </center>

        <div className="mb-6">
          <label className="block text-sm font-medium text-white mb-2">
            Enter the Book title
          </label>
          <input
            value={query}
            onChange={(e) => setQuery(e.target.value)}
            placeholder="Type a book title — e.g. Pride and Prejudice"
            className="w-full rounded-lg p-3 shadow-inner border border-gray-200/20 focus:outline-none"
          />
        </div>

        <div>
          {loading && <div className="text-white">Loading results...</div>}
          {error && <div className="text-red-200">Error: {error}</div>}

          {!loading && !error && books.length === 0 && query && (
            <div className="text-white">No results found.</div>
          )}

          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            {books.map((b) => (
              <article
                key={b.key + Math.random()}
                className="bg-white/10 backdrop-blur-sm rounded-2xl p-4 shadow-md"
              >
                <div className="flex gap-4">
                  <div className="shrink-0 w-20 h-28 bg-gray-100/10 rounded overflow-hidden flex items-center justify-center">
                    {b.cover_i ? (
                      <img
                        alt={b.title}
                        src={`https://covers.openlibrary.org/b/id/${b.cover_i}-M.jpg`}
                        className="w-full h-full object-cover"
                      />
                    ) : (
                      <div className="text-xs text-gray-200/80 p-2 text-center">
                        No cover
                      </div>
                    )}
                  </div>

                  <div className="flex-1">
                    <h2 className="text-white font-semibold">{b.title}</h2>
                    <p className="text-sm text-gray-100/80 mt-1">
                      {b.author_name.length > 0
                        ? b.author_name.join(", ")
                        : "Unknown author"}
                    </p>

                    <div className="mt-3 text-xs text-gray-200/80">
                      {b.first_publish_year && (
                        <div>First published: {b.first_publish_year}</div>
                      )}
                      <div>Editions: {b.edition_count ?? "—"}</div>
                      {b.subject && b.subject.length > 0 && (
                        <div className="mt-2">
                          <span className="font-medium">Subjects:</span>{" "}
                          {b.subject.join(", ")}
                        </div>
                      )}
                    </div>
                  </div>
                </div>
              </article>
            ))}
          </div>
        </div>
        <center>
          <footer className="mt-8 text-xs text-gray-100/70">
            <span className="italic"></span>
          </footer>
        </center>
      </div>
    </div>
  );
}
