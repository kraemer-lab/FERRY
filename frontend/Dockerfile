FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS base
# Apply Alpine security updates on top of the pinned image. Upstream image
# rebuilds can lag the Alpine archive, and the CI scan gates on HIGH/CRITICAL
# findings in the published image.
RUN apk upgrade --no-cache

FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM base AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
RUN addgroup -S ferry && adduser -S -G ferry ferry
# The standalone server does not need npm; removing it also removes its
# bundled dependencies (including node-tar) from the runtime image.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
RUN chown -R ferry:ferry .next public
USER ferry
EXPOSE 3000
CMD ["node", "server.js"]
