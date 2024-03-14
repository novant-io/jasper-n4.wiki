# Feature Roadmap

Capture potential features here, but there is no guarantee they will be implemented (or when).

- [ ] **Check if a point has been moved**  
      Since we resolve by `handle`, if a point has been moved to another source, it will 
      still resolve correctly during a `/values` request. This would likely require storing
      the parent reference(s), and we'd want an efficient way to validate.
