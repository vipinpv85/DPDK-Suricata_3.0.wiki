1. Configure fails for iconv

Answer> in ubuntu iconv header and libraries were missing. So follow steps below
- Fetch latest from `http://ftp.gnu.org/pub/gnu/libiconv/`
- untar content and `./configure; make; make install;`
- retry the configuration.

2. Running application complains about missing libiconv.so

Answer> after issue 1, run `ldconfig -v`.

3. Why is code not updated for new Suricata?

Answer> this is proof of concepts created 5 years back and modified to support DPDK 17.11.3. If there more traction and help from users, new Suricata-dpdk with features enhancements can be considered.

4. `PKG_CHECK_MODULES(DEPS, $pkg_modules)'

Answer> may be depedency issue or failures. example libperl-dev & libgtk2.0-dev.