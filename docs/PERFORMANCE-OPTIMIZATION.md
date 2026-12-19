# Performance optimization

The original reader fetched book metadata, sections, topics per section and content per topic. The combined reader endpoint returns the complete hierarchy in one HTTP request using bulk database reads. For five sections and 25 topics, the theoretical reader request count falls from 32 to 1 (96.9% reduction). This is an illustrative calculation, not a measured benchmark.

Public catalogue and public reader responses use sessionStorage with a 60-second TTL and a 12-entry bound. Catalogue requests share an in-flight promise. Premium reader data is not persisted. Catalogue pages request up to 100 books. Reader requests support cancellation. Dynamic titles and SVG favicons need no backend API calls.

Development-only request logging records method, path, status and duration. Limitations: public data may remain stale until expiry; storage quota can prevent caching; large books increase snapshot size. Runtime benchmarks and deployment verification remain pending.
