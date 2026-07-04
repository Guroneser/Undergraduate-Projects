# Website snippets

## Simple HTML card example

```html
<a class="project-card" href="/pdfs/mech491-diver-finder-underwater-drone-search-rescue.pdf" target="_blank" rel="noopener noreferrer">
  <img src="/thumbnails/mech491-diver-finder-underwater-drone-search-rescue.png" alt="Diver Finder underwater drone CAD model" />
  <h3>Diver Finder V.1: Underwater Drone for Search and Rescue</h3>
  <p>Designed and prototyped a low-cost underwater search-and-rescue drone integrating CAD-based mechanical design, buoyancy control, waterproofing, magnetic torque transfer, and AI-supported camera detection.</p>
</a>
```

## React-style data import option

```js
import projects from './projects.json';

export default function UndergraduateProjects() {
  return (
    <section>
      <h2>Undergraduate Projects</h2>
      <div className="project-grid">
        {projects.map((project) => (
          <a key={project.title} href={project.pdf} target="_blank" rel="noopener noreferrer">
            <img src={project.thumbnail} alt={`${project.title} thumbnail`} />
            <h3>{project.title}</h3>
            <p>{project.description}</p>
          </a>
        ))}
      </div>
    </section>
  );
}
```
