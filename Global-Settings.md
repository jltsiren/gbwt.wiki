## Verbosity

The construction writes **status information** to `stderr`. There are four possible **verbosity levels**, which can be set using `Verbosity::set(size_type new_level)`:

|Level                |Numerical|Description|
|---------------------|:-------:|-----------|
|`Verbosity::SILENT`  |        0|No status information|
|`Verbosity::BASIC`   |        1|Basic progress information and statistics on the input and the final index|
|`Verbosity::EXTENDED`|        2|Adds intermediate statistics for each batch|
|`Verbosity::FULL`    |        3|Adds detailed information for each batch (default)|

## Temporary files

The haplotype generation interface stores **phasing information** in **temporary files** in order to save memory. By default, these files are written to the current **working directory**, but the directory can be changed with TempFile::setDirectory(const std::string& directory).

Typical **space usage** is similar to the `.vcf.gz` file, though it depends on the **number of samples** per file. Because the files are **run-length encoded**, storing many samples per file reduces disk usage while increasing memory usage. In some cases, space usage can be several times higher. For example, run-length encoding does not help with the human chromosome X, if male and female samples are randomly interleaved.

GBWT **deletes** the temporary files under normal circumstances. If haplotype generation **crashes** (e.g. due to invalid data or running out of memory), some files may remain. The **naming scheme** for the temporary files is phasing_host_process_counter (e.g. phasing_vr-4-1-14_15606_40).