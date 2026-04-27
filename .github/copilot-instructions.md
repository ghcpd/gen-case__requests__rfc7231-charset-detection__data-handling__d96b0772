# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_requests.py::TestRequests::test_empty_stream_with_auth_does_not_set_content_length_header tests/test_utils.py::TestSuperLen::test_super_len_tell_ioerror[OSError0] tests/test_utils.py::TestSuperLen::test_super_len_tell_ioerror[OSError1] tests/test_utils.py::TestSuperLen::test_super_len_with_no_matches tests/test_utils.py::test_get_encoding_from_headers[value2-ISO-8859-1] tests/test_utils.py::test_get_encoding_from_headers[value3-ISO-8859-1] -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
