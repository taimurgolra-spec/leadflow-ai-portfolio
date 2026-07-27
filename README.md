# leadflow-ai-portfolio
# create README
cat > README.md <<'EOF'
# LeadFlow AI

UX / UI design portfolio — coming soon.
This repository contains a simple landing page (index.html + style.css).
EOF

# create a small .gitignore
cat > .gitignore <<'EOF'
# macOS
.DS_Store

# Node (if applicable)
node_modules/
dist/
EOF

# create an MIT LICENSE (update YEAR and NAME)
cat > LICENSE <<'EOF'
MIT License

Copyright (c) 2026 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[rest of MIT text — include full standard MIT text when committing]
EOF

# stage and commit
# enable Pages using main branch at root
gh api --method PUT /repos/<owner>/<repo>/pages \
  -f source.branch=main \
  -f source.path="/" \
  -H "Accept: application/vnd.github+json"
  gh api /repos/<owner>/<repo>/pages --jq '.'
git add README.md .gitignore LICENSE
git commit -m "Add README, .gitignore, and MIT license"
git push
