# geocheck_results
PS C:\Users\DLBYC\Desktop\Geo_Check-main> python demo.py
Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings > Apps > Advanced app settings > App execution aliases.
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py

==================================================
AUDITING SYNTHETIC DATASET (Gaussian 50D)
==================================================
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 500 samples x 50 features
Report ID: gc-20261210T114201

ID ARBITRATION
  state: INDETERMINATE
  evidence_level: 2
  metrics.twonn_id: 25.1796
  metrics.d_pr: 45.5057
  metrics.original_dimension: 50
  metrics.global_ratio: 0.9101
  metrics.normalized_gap: 0.4065
  reason: Severe divergence between local and global dimension estimates; current diagnostics cannot distinguish high-dimensional estimator deterioration from full-occupancy nonlinear manifold structure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 0.83 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [WARNING] [PCA]  LD-1 | SSS 0.83 | heuristic - pending validation
    Data shows moderate-to-strong nonlinearity (linearity score < 0.65). Linear PCA may fail to capture the dominant structure.
    -> Next step: Consider Kernel PCA, Isomap, or UMAP for structure-preserving dimensionality reduction.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (California Housing)
==================================================
Traceback (most recent call last):
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1335, in do_open
    h.request(req.get_method(), req.selector, req.data, headers,
    ~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
              encode_chunked=req.has_header('Transfer-encoding'))
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1398, in request
    self._send_request(method, url, body, headers, encode_chunked)
    ~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1444, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
    ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1393, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1153, in _send_output
    self.send(msg)
    ~~~~~~~~~^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1097, in send
    self.connect()
    ~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1543, in connect
    self.sock = self._context.wrap_socket(self.sock,
                ~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^
                                          server_hostname=server_hostname)
                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 469, in wrap_socket
    return self.sslsocket_class._create(
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
        sock=sock,
        ^^^^^^^^^^
    ...<5 lines>...
        session=session
        ^^^^^^^^^^^^^^^
    )
    ^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 1103, in _create
    self.do_handshake()
    ~~~~~~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 1434, in do_handshake
    self._sslobj.do_handshake()
    ~~~~~~~~~~~~~~~~~~~~~~~~~^^
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Basic Constraints of CA cert not marked critical (_ssl.c:1147)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\demo.py", line 37, in <module>
    run_real_world()
    ~~~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\demo.py", line 26, in run_real_world
    data = fetch_california_housing()
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\utils\_param_validation.py", line 218, in wrapper
    return func(*args, **kwargs)
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\datasets\_california_housing.py", line 167, in fetch_california_housing
    archive_path = _fetch_remote(
        ARCHIVE,
    ...<2 lines>...
        delay=delay,
    )
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\datasets\_base.py", line 1462, in _fetch_remote
    urlretrieve(remote.url, temp_file_path)
    ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 212, in urlretrieve
    with contextlib.closing(urlopen(url, data)) as fp:
                            ~~~~~~~^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 187, in urlopen
    return opener.open(url, data, timeout)
           ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 489, in open
    response = self._open(req, data)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 506, in _open
    result = self._call_chain(self.handle_open, protocol, protocol +
                              '_open', req)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 466, in _call_chain
    result = func(*args)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1383, in https_open
    return self.do_open(http.client.HTTPSConnection, req,
           ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                        context=self._context)
                        ^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1338, in do_open
    raise URLError(err)
urllib.error.URLError: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Basic Constraints of CA cert not marked critical (_ssl.c:1147)>
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py

==================================================
AUDITING SYNTHETIC DATASET (Gaussian 50D)
==================================================
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 500 samples x 50 features
Report ID: gc-20261210T114216

ID ARBITRATION
  state: INDETERMINATE
  evidence_level: 2
  metrics.twonn_id: 25.1796
  metrics.d_pr: 45.5057
  metrics.original_dimension: 50
  metrics.global_ratio: 0.9101
  metrics.normalized_gap: 0.4065
  reason: Severe divergence between local and global dimension estimates; current diagnostics cannot distinguish high-dimensional estimator deterioration from full-occupancy nonlinear manifold structure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 0.83 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [WARNING] [PCA]  LD-1 | SSS 0.83 | heuristic - pending validation
    Data shows moderate-to-strong nonlinearity (linearity score < 0.65). Linear PCA may fail to capture the dominant structure.
    -> Next step: Consider Kernel PCA, Isomap, or UMAP for structure-preserving dimensionality reduction.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (California Housing)
==================================================
Traceback (most recent call last):
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1335, in do_open
    h.request(req.get_method(), req.selector, req.data, headers,
    ~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
              encode_chunked=req.has_header('Transfer-encoding'))
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1398, in request
    self._send_request(method, url, body, headers, encode_chunked)
    ~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1444, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
    ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1393, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1153, in _send_output
    self.send(msg)
    ~~~~~~~~~^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1097, in send
    self.connect()
    ~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1543, in connect
    self.sock = self._context.wrap_socket(self.sock,
                ~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^
                                          server_hostname=server_hostname)
                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 469, in wrap_socket
    return self.sslsocket_class._create(
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
        sock=sock,
        ^^^^^^^^^^
    ...<5 lines>...
        session=session
        ^^^^^^^^^^^^^^^
    )
    ^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 1103, in _create
    self.do_handshake()
    ~~~~~~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 1434, in do_handshake
    self._sslobj.do_handshake()
    ~~~~~~~~~~~~~~~~~~~~~~~~~^^
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Basic Constraints of CA cert not marked critical (_ssl.c:1147)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\demo.py", line 37, in <module>
    run_real_world()
    ~~~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\demo.py", line 26, in run_real_world
    data = fetch_california_housing()
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\utils\_param_validation.py", line 218, in wrapper
    return func(*args, **kwargs)
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\datasets\_california_housing.py", line 167, in fetch_california_housing
    archive_path = _fetch_remote(
        ARCHIVE,
    ...<2 lines>...
        delay=delay,
    )
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\datasets\_base.py", line 1462, in _fetch_remote
    urlretrieve(remote.url, temp_file_path)
    ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 212, in urlretrieve
    with contextlib.closing(urlopen(url, data)) as fp:
                            ~~~~~~~^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 187, in urlopen
    return opener.open(url, data, timeout)
           ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 489, in open
    response = self._open(req, data)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 506, in _open
    result = self._call_chain(self.handle_open, protocol, protocol +
                              '_open', req)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 466, in _call_chain
    result = func(*args)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1383, in https_open
    return self.do_open(http.client.HTTPSConnection, req,
           ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                        context=self._context)
                        ^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1338, in do_open
    raise URLError(err)
urllib.error.URLError: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Basic Constraints of CA cert not marked critical (_ssl.c:1147)>
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py

==================================================
AUDITING SYNTHETIC DATASET (Gaussian 50D)
==================================================
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 500 samples x 50 features
Report ID: gc-20261210T114544

ID ARBITRATION
  state: INDETERMINATE
  evidence_level: 2
  metrics.twonn_id: 25.1796
  metrics.d_pr: 45.5057
  metrics.original_dimension: 50
  metrics.global_ratio: 0.9101
  metrics.normalized_gap: 0.4065
  reason: Severe divergence between local and global dimension estimates; current diagnostics cannot distinguish high-dimensional estimator deterioration from full-occupancy nonlinear manifold structure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 0.83 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [WARNING] [PCA]  LD-1 | SSS 0.83 | heuristic - pending validation
    Data shows moderate-to-strong nonlinearity (linearity score < 0.65). Linear PCA may fail to capture the dominant structure.
    -> Next step: Consider Kernel PCA, Isomap, or UMAP for structure-preserving dimensionality reduction.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (California Housing)
==================================================
Traceback (most recent call last):
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1335, in do_open
    h.request(req.get_method(), req.selector, req.data, headers,
    ~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
              encode_chunked=req.has_header('Transfer-encoding'))
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1398, in request
    self._send_request(method, url, body, headers, encode_chunked)
    ~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1444, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
    ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1393, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1153, in _send_output
    self.send(msg)
    ~~~~~~~~~^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1097, in send
    self.connect()
    ~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\http\client.py", line 1543, in connect
    self.sock = self._context.wrap_socket(self.sock,
                ~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^
                                          server_hostname=server_hostname)
                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 469, in wrap_socket
    return self.sslsocket_class._create(
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
        sock=sock,
        ^^^^^^^^^^
    ...<5 lines>...
        session=session
        ^^^^^^^^^^^^^^^
    )
    ^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 1103, in _create
    self.do_handshake()
    ~~~~~~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\ssl.py", line 1434, in do_handshake
    self._sslobj.do_handshake()
    ~~~~~~~~~~~~~~~~~~~~~~~~~^^
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Basic Constraints of CA cert not marked critical (_ssl.c:1147)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\demo.py", line 37, in <module>
    run_real_world()
    ~~~~~~~~~~~~~~^^
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\demo.py", line 26, in run_real_world
    data = fetch_california_housing()
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\utils\_param_validation.py", line 218, in wrapper
    return func(*args, **kwargs)
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\datasets\_california_housing.py", line 167, in fetch_california_housing
    archive_path = _fetch_remote(
        ARCHIVE,
    ...<2 lines>...
        delay=delay,
    )
  File "C:\Users\DLBYC\Desktop\Geo_Check-main\.venv\Lib\site-packages\sklearn\datasets\_base.py", line 1462, in _fetch_remote
    urlretrieve(remote.url, temp_file_path)
    ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 212, in urlretrieve
    with contextlib.closing(urlopen(url, data)) as fp:
                            ~~~~~~~^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 187, in urlopen
    return opener.open(url, data, timeout)
           ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 489, in open
    response = self._open(req, data)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 506, in _open
    result = self._call_chain(self.handle_open, protocol, protocol +
                              '_open', req)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 466, in _call_chain
    result = func(*args)
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1383, in https_open
    return self.do_open(http.client.HTTPSConnection, req,
           ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                        context=self._context)
                        ^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\DLBYC\AppData\Roaming\uv\python\cpython-3.15-windows-x86_64-none\Lib\urllib\request.py", line 1338, in do_open
    raise URLError(err)
urllib.error.URLError: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Basic Constraints of CA cert not marked critical (_ssl.c:1147)>
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py

==================================================
AUDITING SYNTHETIC DATASET (Gaussian 50D)
==================================================
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 500 samples x 50 features
Report ID: gc-20261210T115100

ID ARBITRATION
  state: INDETERMINATE
  evidence_level: 2
  metrics.twonn_id: 25.1796
  metrics.d_pr: 45.5057
  metrics.original_dimension: 50
  metrics.global_ratio: 0.9101
  metrics.normalized_gap: 0.4065
  reason: Severe divergence between local and global dimension estimates; current diagnostics cannot distinguish high-dimensional estimator deterioration from full-occupancy nonlinear manifold structure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 0.83 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [WARNING] [PCA]  LD-1 | SSS 0.83 | heuristic - pending validation
    Data shows moderate-to-strong nonlinearity (linearity score < 0.65). Linear PCA may fail to capture the dominant structure.
    -> Next step: Consider Kernel PCA, Isomap, or UMAP for structure-preserving dimensionality reduction.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (California Housing)
==================================================
GeoCheck Audit Report -- geometry: high_dimensional_ambient
Dataset: 20640 samples x 8 features
Report ID: gc-20261210T115106

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 3.6172
  metrics.d_pr: 1.0004
  metrics.original_dimension: 8
  metrics.global_ratio: 0.1251
  metrics.normalized_gap: -0.3271
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [ADVISORY] [KMeans]  NM-1 | SSS 0.17 | heuristic - pending validation
    This dataset does not show low-dimensional manifold structure. Manifold-specific warnings do not apply.
    -> Next step: No action needed; this is contextual information, not a concern.
  [ADVISORY] [PCA]  NM-1 | SSS 0.17 | heuristic - pending validation
    This dataset does not show low-dimensional manifold structure. Manifold-specific warnings do not apply.
    -> Next step: No action needed; this is contextual information, not a concern.
  [ADVISORY] [DBSCAN]  NM-1 | SSS 0.17 | heuristic - pending validation
    This dataset does not show low-dimensional manifold structure. Manifold-specific warnings do not apply.
    -> Next step: No action needed; this is contextual information, not a concern.
  [ADVISORY] [HDBSCAN]  NM-1 | SSS 0.17 | heuristic - pending validation
    This dataset does not show low-dimensional manifold structure. Manifold-specific warnings do not apply.
    -> Next step: No action needed; this is contextual information, not a concern.

ADVISORIES
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py --datasets iris wine breast-cancer digits

==================================================
AUDITING REAL WORLD DATASET (Iris)
==================================================
GeoCheck Audit Report -- geometry: ambiguous (ambiguous)
Dataset: 150 samples x 4 features
Report ID: gc-20261210T120334

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 3.3122
  metrics.d_pr: 1.1654
  metrics.original_dimension: 4
  metrics.global_ratio: 0.2914
  metrics.normalized_gap: -0.5367
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [COMPATIBLE] [KMeans]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for KMeans.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [PCA]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for PCA.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  This dataset has fewer than 500 samples. Diagnostic confidence is capped at low_confidence accordingly (resolves pre-mortem finding F15); treat all outputs as preliminary.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (Wine)
==================================================
GeoCheck Audit Report -- geometry: linear_subspace
Dataset: 178 samples x 13 features
Report ID: gc-20261210T120335

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 2.4314
  metrics.d_pr: 1.0038
  metrics.original_dimension: 13
  metrics.global_ratio: 0.0772
  metrics.normalized_gap: -0.1098
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [COMPATIBLE] [KMeans]  DEFAULT-COMPATIBLE | SSS 1.00 | n/a
    No specific geometric concern identified for KMeans.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [PCA]  DEFAULT-COMPATIBLE | SSS 1.00 | n/a
    No specific geometric concern identified for PCA.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 1.00 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 1.00 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  This dataset has fewer than 500 samples. Diagnostic confidence is capped at low_confidence accordingly (resolves pre-mortem finding F15); treat all outputs as preliminary.
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (Breast Cancer)
==================================================
GeoCheck Audit Report -- geometry: linear_subspace
Dataset: 569 samples x 30 features
Report ID: gc-20261210T120338

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 3.4948
  metrics.d_pr: 1.0366
  metrics.original_dimension: 30
  metrics.global_ratio: 0.0346
  metrics.normalized_gap: -0.0819
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [POSITIVE_ADVISORY] [PCA]  PA-2 | SSS 0.83 | heuristic - pending validation
    Data shows strong linear structure (linearity score > 0.80). This matches PCA's core assumption well.
    -> Next step: No geometric concerns identified for PCA on this dataset.
  [COMPATIBLE] [KMeans]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for KMeans.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.83 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42

==================================================
AUDITING REAL WORLD DATASET (Digits)
==================================================
GeoCheck Audit Report -- geometry: discrete_geometry
Dataset: 1797 samples x 61 features
Report ID: gc-20261210T120347

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 8.9082
  metrics.d_pr: 13.1685
  metrics.original_dimension: 64
  metrics.global_ratio: 0.2058
  metrics.normalized_gap: 0.0666
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [COMPATIBLE] [KMeans]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for KMeans.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [PCA]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for PCA.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.67 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  Column(s) [0, 32, 39] are constant and were removed before geometric diagnostics.
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py --datasets mnist --max-samples 2000

==================================================
AUDITING REAL WORLD DATASET (MNIST)
==================================================
Using a deterministic sample of 2000 from 70000 rows.
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 2000 samples x 622 features
Report ID: gc-20261210T121055

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 13.1526
  metrics.d_pr: 30.1391
  metrics.original_dimension: 784
  metrics.global_ratio: 0.0384
  metrics.normalized_gap: 0.0217
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 1.00 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [WARNING] [PCA]  LD-1 | SSS 1.00 | heuristic - pending validation
    Data shows moderate-to-strong nonlinearity (linearity score < 0.65). Linear PCA may fail to capture the dominant structure.
    -> Next step: Consider Kernel PCA, Isomap, or UMAP for structure-preserving dimensionality reduction.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 1.00 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 1.00 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  Column(s) [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 39, 40, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 110, 111, 112, 113, 114, 115, 138, 139, 140, 141, 142, 167, 168, 169, 170, 195, 196, 224, 252, 280, 307, 308, 335, 336, 337, 362, 363, 364, 365, 366, 391, 392, 393, 419, 420, 421, 447, 448, 449, 475, 476, 477, 503, 504, 505, 531, 532, 533, 560, 561, 588, 589, 615, 616, 617, 643, 644, 645, 646, 670, 671, 672, 673, 674, 698, 699, 700, 701, 702, 724, 726, 727, 728, 729, 730, 731, 732, 752, 753, 754, 755, 756, 757, 758, 759, 760, 761, 765, 777, 778, 779, 780, 781, 782, 783] are constant and were removed before geometric diagnostics.
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py --datasets mnist 
   
==================================================
AUDITING REAL WORLD DATASET (MNIST)
==================================================
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 70000 samples x 719 features
Report ID: gc-20261210T121858

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 13.9896
  metrics.d_pr: 30.5368
  metrics.original_dimension: 784
  metrics.global_ratio: 0.0389
  metrics.normalized_gap: 0.0211
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 0.33 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [COMPATIBLE] [PCA]  DEFAULT-COMPATIBLE | SSS 0.33 | n/a
    No specific geometric concern identified for PCA.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.33 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.33 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  Column(s) [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 52, 53, 54, 55, 56, 57, 82, 83, 84, 85, 111, 112, 140, 168, 476, 560, 644, 671, 672, 673, 699, 700, 701, 727, 728, 729, 730, 754, 755, 756, 757, 758, 759, 780, 781, 782, 783] are constant and were removed before geometric diagnostics.
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42
PS C:\Users\DLBYC\Desktop\Geo_Check-main> .\.venv\Scripts\python.exe .\demo.py --datasets covertype

==================================================
AUDITING REAL WORLD DATASET (Covertype)
==================================================
GeoCheck Audit Report -- geometry: low_dimensional_manifold
Dataset: 581012 samples x 54 features
Report ID: gc-20261210T122526

ID ARBITRATION
  state: RELIABLE
  evidence_level: 0
  metrics.twonn_id: 2.8960
  metrics.d_pr: 1.8737
  metrics.original_dimension: 54
  metrics.global_ratio: 0.0347
  metrics.normalized_gap: -0.0189
  reason: No strong evidence of high-dimensional TwoNN estimator failure.

VIOLATIONS AND ADVISORIES
  [WARNING] [KMeans]  EC-1 | SSS 0.17 | heuristic - pending validation
    Data exhibits low-dimensional manifold structure. KMeans assumes convex, spherical clusters and will incorrectly fragment curved manifolds.
    -> Next step: Consider HDBSCAN, DBSCAN, or Spectral Clustering which can follow manifold geometry.
  [WARNING] [PCA]  LD-1 | SSS 0.17 | heuristic - pending validation
    Data shows moderate-to-strong nonlinearity (linearity score < 0.65). Linear PCA may fail to capture the dominant structure.
    -> Next step: Consider Kernel PCA, Isomap, or UMAP for structure-preserving dimensionality reduction.
  [COMPATIBLE] [DBSCAN]  DEFAULT-COMPATIBLE | SSS 0.17 | n/a
    No specific geometric concern identified for DBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.
  [COMPATIBLE] [HDBSCAN]  DEFAULT-COMPATIBLE | SSS 0.17 | n/a
    No specific geometric concern identified for HDBSCAN.
    -> Next step: Proceed; validate empirically as with any clustering/PCA run.

ADVISORIES
  Feature scales vary by more than 100x across columns. Geometric diagnostics (especially density and distortion) are scale-sensitive; consider standardising features first.

Reproducibility: master_seed=42
PS C:\Users\DLBYC\Desktop\Geo_Check-main> 
















###code 



import argparse
from pathlib import Path

import numpy as np
from sklearn.datasets import (
    fetch_california_housing,
    fetch_covtype,
    fetch_openml,
    get_data_home,
    load_breast_cancer,
    load_digits,
    load_iris,
    load_wine,
)
from sklearn.impute import SimpleImputer

import geocheck


def run_synthetic():
    print("\n" + "=" * 50)
    print("AUDITING SYNTHETIC DATASET (Gaussian 50D)")
    print("=" * 50)

    np.random.seed(42)
    X_synthetic = np.random.randn(500, 50)
    report = geocheck.audit(X_synthetic)
    print(report.to_console())


def _load_openml_features(data_id):
    features, _ = fetch_openml(data_id=data_id, as_frame=False, return_X_y=True)
    return np.asarray(features)


def _load_mnist():
    cache_path = Path(get_data_home()) / "geocheck" / "mnist_784_features.npy"
    if cache_path.is_file():
        return np.load(cache_path, mmap_mode="r")

    features, _ = fetch_openml(
        name="mnist_784",
        version=1,
        as_frame=False,
        return_X_y=True,
    )
    return np.asarray(features)


def _load_mice_protein():
    features = _load_openml_features(40966)
    # Median-impute missing values without dropping rows or features.
    return SimpleImputer(strategy="median", keep_empty_features=True).fit_transform(features)


REAL_WORLD_DATASETS = {
    "iris": ("Iris", lambda: load_iris(return_X_y=True)[0]),
    "wine": ("Wine", lambda: load_wine(return_X_y=True)[0]),
    "breast-cancer": ("Breast Cancer", lambda: load_breast_cancer(return_X_y=True)[0]),
    "california-housing": (
        "California Housing",
        lambda: fetch_california_housing(return_X_y=True)[0],
    ),
    "mice-protein": ("Mice Protein", _load_mice_protein),
    "eeg-eye-state": ("EEG Eye State", lambda: _load_openml_features(1471)),
    "digits": ("Digits", lambda: load_digits(return_X_y=True)[0]),
    "mnist": ("MNIST", _load_mnist),
    "covertype": ("Covertype", lambda: fetch_covtype(return_X_y=True)[0]),
}


def run_real_world(dataset_key, max_samples=None):
    name, loader = REAL_WORLD_DATASETS[dataset_key]
    print("\n" + "=" * 50)
    print(f"AUDITING REAL WORLD DATASET ({name})")
    print("=" * 50)

    features = loader()
    if max_samples is not None and len(features) > max_samples:
        original_samples = len(features)
        rng = np.random.default_rng(42)
        indices = rng.choice(original_samples, size=max_samples, replace=False)
        features = features[indices]
        print(f"Using a deterministic sample of {max_samples} from {original_samples} rows.")

    report = geocheck.audit(features)
    print(report.to_console())


def main():
    parser = argparse.ArgumentParser(
        description="Run GeoCheck demo dataset audits.",
        epilog=(
            "Mice Protein, EEG Eye State, MNIST, and Covertype may need downloads. "
            "MNIST and Covertype audits can be resource-intensive."
        ),
    )
    parser.add_argument(
        "--datasets",
        nargs="+",
        choices=["all", *REAL_WORLD_DATASETS],
        help="Audit selected datasets; use 'all' to run the full real-world suite.",
    )
    parser.add_argument(
        "--max-samples",
        type=int,
        help="Optionally audit a deterministic random sample of at most this many rows.",
    )
    args = parser.parse_args()

    if args.max_samples is not None and args.max_samples < 1:
        parser.error("--max-samples must be a positive integer.")

    if args.datasets is None:
        run_synthetic()
        datasets = ["california-housing"]
    elif "all" in args.datasets:
        if len(args.datasets) != 1:
            parser.error("'all' cannot be combined with individual dataset names.")
        datasets = list(REAL_WORLD_DATASETS)
    else:
        datasets = args.datasets

    for dataset_key in datasets:
        run_real_world(dataset_key, max_samples=args.max_samples)


if __name__ == "__main__":
    main()

