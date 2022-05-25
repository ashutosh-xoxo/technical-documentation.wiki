### Stack 
React, Redux, GraphQL, Styled Components, SCSS, Git

### Local setup (WIP)

**Step 1:** - Install Node using NVM (Node version recommended: v12.21.0)

First install NVM
Run below code to [install NVM](https://nodesource.com/blog/installing-node-js-tutorial-using-nvm-on-mac-os-x-and-ubuntu/)
`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash`

Install Node
nvm i v12.21.0
nvm use v12.21.0

**Step 2: ** - Create a [GITHUB ](https://github.com/)account with your official email id

**Step 3: ** - 
Generate [SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) key on your local machine

`ssh-keygen -t ed25519 -C “user@empuls.com”`

`Copy (pbcopy < ~/.ssh/id_ed25519.pub)` past the public key from .ssh into Git ssh dashboard

**Step 4: ** - 
Checkout below code base
`git clone [git@github.com](mailto:git@github.com):giftxoxodev/etpauth.git`

**Step 5: ** - Install nodemon globally
`npm install -g nodemon`

**Step 6: ** - Add the chaabi_frontend.js file in the root etpui dir
- https://github.com/ashutosh-xoxo/technical-documentation/wiki/chaabi_frontend.js-file-sample

**Step 7: ** - Run command the src dir of etpui
- `nodemon enterprise_frontend.js`
- `npm start`







