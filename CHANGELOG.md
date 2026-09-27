# Changelog

All notable changes to the official GakrCLI plugin marketplace will be documented in this file.

## [Unreleased]

### Added
- Added the `docx` skill plugin for comprehensive document creation, editing, and analysis with support for tracked changes, comments, formatting preservation, and text extraction using pandoc, docx-js, and python-docx.
- Added the `pdf` skill plugin for comprehensive PDF manipulation including text/table extraction, PDF creation, merging/splitting, form handling, watermarking, and encryption using pypdf, pdfplumber, reportlab, and qpdf.
- Added the `pptx` skill plugin for presentation creation, editing, and analysis with HTML-to-PPTX conversion, template-based workflows, and OOXML editing using html2pptx, PptxGenJS, and python-pptx.
- Added the `xlsx` skill plugin for spreadsheet creation, editing, and analysis with formula preservation, financial modeling standards, and LibreOffice-based recalculation using openpyxl and pandas.
- Added the `fakechat` channel plugin for testing GAKRCLI channel delivery, replies, edits, and file uploads through a localhost web UI.

### Removed
- Removed the `docx-toolkit` external MCP plugin (replaced by the `docx` skill plugin which uses standard tools like pandoc, python-docx, and docx-js for document operations).
- Removed the `pdf-toolkit` external MCP plugin (replaced by the `pdf` skill plugin which uses standard tools like pypdf, pdfplumber, and reportlab for PDF operations).

### Fixed
- Made the official marketplace manifest pass GakrCLI's plugin validator by moving the marketplace description into supported metadata.
- Ignored plugin `node_modules/` directories so channel MCP runtime dependency installs do not dirty the source checkout.
- Made the Telegram channel MCP server exit when bot polling cannot run, so `/mcp` reports a real failure instead of showing connected while inbound Telegram messages are not being received.
- Made the Telegram bot reply with a setup hint when an inbound message reaches the bot but the current GakrCLI session has not registered Telegram channel delivery.
- Kept the Telegram typing indicator alive while a channel message is pending, stopped it when reply/edit sends, and reinforced that Telegram replies should be sent through the Telegram MCP tools only.
- Documented the `--channels plugin:telegram@gakrcli-plugins-official` startup command in the marketplace and Telegram plugin READMEs, including the local `node dist/cli.mjs` form and `/reload-plugins` verification.
