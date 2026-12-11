# Nepal Hydrography Baseline 001

# नेपालको जलभूगोल: प्रारम्भिक आधाररेखा ००१

**Programme:** ZERO Research Lab × ZERO Nepal Encyclopedia  
**Date:** 11 December 2026  
**Status:** Preliminary desk research; not a complete national inventory

## English summary

The 2021 National Lake Conservation Development Committee (NLCDC) inventory documents 626 lakes across all seven provinces, but explicitly limits its scope to lakes below 3,000 metres above mean sea level. It acknowledges that many higher-altitude and glacial lakes are missing. This is a documented scope limitation, not evidence that all omitted features are unknown or newly discovered.

The Department of Hydrology and Meteorology (DHM) public bathymetry table lists 11 surveyed lakes. A first-pass coordinate screen flags the published Rupa Lake coordinate (31.1515 N, 51.1404 E) as outside a broad Nepal screening rectangle. This is a data-quality flag only; the original record must be checked with DHM and against authoritative geographic data. No coordinate has been silently corrected.

A 2026 Glacial Lake Observatory study provides annual Sentinel-1 and Sentinel-2 lake outlines for 2017–2024 across Nepal and transboundary catchments. It reports 2,967 unique lakes from Sentinel-1 and 4,150 from Sentinel-2, with reported F1 scores of 0.80–0.92. These are sensor-specific mapped lake sets in the study region, not a count of newly discovered lakes in Nepal.

## नेपाली सारांश

राष्ट्रिय ताल संरक्षण विकास समिति (NLCDC) को सन् २०२१ को राष्ट्रिय ताल सूचीमा सातै प्रदेशका ६२६ वटा ताल समेटिएका छन्। तर उक्त सूचीको अध्ययन क्षेत्र समुद्र सतहबाट ३,००० मिटरभन्दा कम उचाइका तालमा सीमित रहेको प्रतिवेदनले स्पष्ट पारेको छ। उच्च हिमाली क्षेत्रमा रहेका धेरै हिमताल तथा अन्य तालहरू उक्त प्रकाशनमा छुटेका हुन सक्ने कुरा पनि प्रतिवेदनमै उल्लेख छ। यो सूचीको कार्यक्षेत्रसम्बन्धी सीमा हो; छुटेका सबै ताल नयाँ वा स्थानीय समुदायलाई अज्ञात छन् भन्ने प्रमाण होइन।

जल तथा मौसम विज्ञान विभाग (DHM) को सार्वजनिक बाथिमेट्री तालिकामा सर्वेक्षण गरिएका ११ वटा तालका विवरण छन्। प्रारम्भिक निर्देशाङ्क परीक्षणमा रूपा तालका लागि प्रकाशित ३१.१५१५° उत्तर र ५१.१४०४° पूर्व निर्देशाङ्क नेपालको फराकिलो परीक्षण क्षेत्रभन्दा बाहिर देखिएको छ। यसलाई तथ्याङ्क गुणस्तरसम्बन्धी जाँच आवश्यक पर्ने संकेतका रूपमा मात्र लिइएको छ। विभागसँग पुष्टि नगरी वा आधिकारिक भौगोलिक तथ्याङ्कसँग जाँच नगरी निर्देशाङ्क सच्याइएको छैन।

सन् २०२६ मा प्रकाशित Glacial Lake Observatory अध्ययनले सन् २०१७ देखि २०२४ सम्म Sentinel-1 र Sentinel-2 उपग्रह चित्रबाट नेपाल तथा सीमापारका जलाधार क्षेत्रमा वार्षिक हिमतालका आकृति नक्साङ्कन गरेको छ। अध्ययनले Sentinel-1 बाट २,९६७ र Sentinel-2 बाट ४,१५० विशिष्ट ताल पहिचान गरेको प्रतिवेदन दिएको छ। यी अध्ययन क्षेत्र र सेन्सरअनुसारका नक्साङ्कित तालका सङ्ख्या हुन्; नेपालभित्र नयाँ पत्ता लागेका तालको सङ्ख्या होइनन्।

## Evidence register

1. NLCDC (2021), *Inventory of Lakes in Nepal (Main Report)*. The report states 626 lakes and explicitly notes its below-3,000-metre scope and omission of many higher-altitude lakes. https://giwmscdnone.gov.np/media/pdf_upload/Final%20list%20of%20lakes%20in%20Nepal%20%28Main%20Report%29_yvqt1no.pdf
2. DHM, *Lakes and Reservoirs / Bathymetry Data of Different Lakes*. Public table with survey year, coordinates, altitude, maximum depth and surface area. https://dhm.gov.np/hydrology/lakes-and-reservoirs
3. Rawlins et al. (2026), *Glacial Lake Observatory: annual dataset of glacial lakes in Nepal and transboundary catchments (2017–2024)*, Earth System Science Data 18, 5143–5165. https://doi.org/10.5194/essd-18-5143-2026
4. HydroSHEDS, *HydroLAKES*. Global lake polygons with a stated minimum mapped area of 10 ha. https://www.hydrosheds.org/products/hydrolakes

## Reproducible first-pass test

Repository: ZEROAILAB/nepal-geodata

- Input: data/raw/dhm_lake_bathymetry_2026-12-11.csv
- Script: scripts/audit_dhm_lakes.py
- Output: data/processed/dhm_lake_coordinate_audit.json

Run:

    python3 scripts/audit_dhm_lakes.py

Result: 11 rows screened; 1 coordinate flagged for review. The rectangular screen is a coarse heuristic, not a point-in-polygon test against Nepal's official boundary.

## Next steps

1. Obtain and checksum the NLCDC main report and district annexes; extract lake-level records and source metadata.
2. Obtain DHM source confirmation for the Rupa Lake coordinate and request any downloadable tabular/spatial data through the department's data process.
3. Download the latest GLO record (Zenodo record 19370146, version 2); inspect its README, CRS, licence and Nepal coverage before processing.
4. Obtain HydroLAKES and HydroRIVERS with attribution and preserve product version and licence.
5. Acquire a licensed official Nepal boundary layer for exact clipping and point-in-polygon validation.
6. Reconcile records by geometry, names and source identifiers; preserve unmatched and disputed records as review candidates.
7. Extend the workflow to rivers, streams, springs and wetlands, then prepare a nationwide coverage-gap map.

## Limitations

This baseline is a desk-research snapshot. It is not a complete inventory, field survey, hydrological assessment or claim of new discovery. Dataset availability does not automatically grant redistribution rights. Community names and local knowledge must be collected with attribution, consent and appropriate safeguards.
