ARG COMPILE_IMAGE=scratch
FROM ${COMPILE_IMAGE} AS build

FROM skpr/nginx-drupal:v2-stable
COPY --chown=skpr:skpr --from=build /data /data
