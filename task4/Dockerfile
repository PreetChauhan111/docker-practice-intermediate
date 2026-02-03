FROM node:alpine

WORKDIR /app

COPY package*.json ./
RUN npm install 

EXPOSE 3000

CMD ["npm", "run", "dev"]

# docker run -dp 3000:3000 \
# --name node-container \
# --mount type=bind,source=$PWD,target=/app \
# --mount type=volume,source=node_modules,target=/app/node_modules \
# node-image