# freemkv Unraid templates

Docker templates for running [freemkv-library](https://freemkv.org/docs/library/)
on Unraid. It is the freemkv web server: insert a disc, get an MKV.

## Install

1. In the Unraid web UI, go to **Docker**, scroll to **Template Repositories**,
   add this URL and click **Save**:

   ```
   https://github.com/freemkv/unraid-templates
   ```

2. Go to **Docker**, then **Add Container**, and pick **freemkv-library** from
   the template list.
3. Check the paths (Config, Output, Staging, Keys) and click **Apply**.
4. Open `http://<unraid-ip>:8080`.

To skip adding the repository, paste the template URL directly:
`https://raw.githubusercontent.com/freemkv/unraid-templates/main/freemkv-library.xml`

The container must stay **Privileged**. Without it no optical drives are
detected. Blu-ray and UHD need
[decryption keys](https://freemkv.org/docs/decryption-keys/); DVDs need none.
