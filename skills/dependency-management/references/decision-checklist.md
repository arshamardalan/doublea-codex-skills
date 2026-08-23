# Dependency Decision Checklist

Before adding or replacing an important dependency, ask:

- Is there already a project-native solution?
- Is the capability small enough to implement safely without a dependency?
- Is the package actively maintained?
- Are version/runtime requirements compatible?
- Is its security history acceptable for the use case?
- Is the license compatible with intended distribution?
- What is the transitive dependency and bundle/runtime cost?
- Is there meaningful vendor or API lock-in?
- Does it create recurring service cost?
- What is the migration/exit path?
