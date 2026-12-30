# Feature: parking permits (complete source, pseudocode)

    // domain/request_permit
    class RequestPermit(permits: PermitRepository)
        run(vehicle, days, atNight):
            if days < 1: fail TooShort
            if vehicle.isTrailer and days > 7: fail TooLong
            if days > 30: fail TooLong
            permits.add(Permit(vehicle, days, atNight))

    // domain/permit_repository
    interface PermitRepository
        add(permit: Permit)
        all(): List of Permit

    // presentation/permit_controller
    class PermitController(requestPermit: RequestPermit)
        message = none
        onRequest(vehicle, days, atNight):
            if days < 1: message = Texts.chooseDays; return
            result = requestPermit.run(vehicle, days, atNight)
            message = result.ok ? Texts.requested : Texts.notPossible

    // presentation/permit_screen, scrolls, works at every supported size
    class PermitScreen(controller: PermitController, vehicle)
        showHelp = false
        render:
            DayPicker(from: 1, to: vehicle.isTrailer ? 7 : 30)
            if vehicle.isElectric or vehicle.isMotorcycle:
                Switch(Texts.nightPermit, onChange: setAtNight)
            if showHelp: Text(Texts.help)
            Button(Texts.request,
                onPress: controller.onRequest(vehicle, days, atNight))
            Text(controller.message)

    // Requirement: only electric vehicles and motorcycles get night permits.

    // data/city_permit_repository
    class CityPermitRepository(uploads: UploadService, register: CityRegister)
            implements PermitRepository
        add(permit):
            // Keeps the owner's papers on the upload server until the
            // register has taken them. The register then deletes them.
            upload = uploads.store(permit.vehicle.papers)
            register.add(toEntry(permit), upload.id)
        all(): return register.entries().map(toPermit)

        toPermit(entry):
            return Permit(
                number: entry.number ?? randomDigits(8),
                colour: entry.colour ?? "unknown",
                vehicle: toVehicle(entry),
                days: entry.days, atNight: entry.night)

    // data/permit_export, implements domain interface PermitExport
    class FilePermitExport(files: FileService) implements PermitExport
        run(permits):
            temporary = files.createTemporary()
            try:
                temporary.write(toLines(permits))
                files.moveToDownloads(temporary)
            finally:
                files.deleteIfPresent(temporary)

    // composition root
    permits = CityPermitRepository(HttpUploadService(config), HttpCityRegister(config))
    requestPermit = RequestPermit(permits)
    permitExport = FilePermitExport(LocalFileService())
    permitController = PermitController(requestPermit)

    // tests
    request_permit_test: checks TooShort and TooLong with a fake repository.
    No other tests.
